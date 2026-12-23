# 從零手刻 AI 開發計畫（C/C++）

> **目前階段**：`v0.1` — 最基礎函式庫（`mini_ml` Core）與首個驗收閉環  
> **搭配圖表**：`./roadmap.svg`（與本文件放在同一目錄即可離線顯示）

![從零手刻 AI 開發路線圖](./roadmap.svg)

---

## 一、專案目標與起點

### 1.1 終極目標
- **不依賴 Python 與現成 AI 框架**（如 PyTorch、TensorFlow、Eigen），從最底層以 **C/C++** 親手實作一套數值運算與 AI 引擎。
- 透過「自己寫一遍」徹底弄懂矩陣運算、梯度下降、自動微分、神經網路乃至後續序列／混合推理架構的底層原理，而非只會呼叫套件 API。
- 追求**每個階段都能獨立跑起來與驗證**，避免寫到一半因為資料結構設計錯誤而全部重構。

### 1.2 起點與架構取捨
- **起步環境**：C++17 標準函式庫、CMake 或 Makefile、極簡手寫單元測試（零外部測試框架）。
- **寫法風格**：採用 **「C 風格的扁平連續記憶體布局 ＋ C++17 輕量封裝」**。
  - 初期先用 `std::vector<Scalar>` 管理連續一維記憶體，專注把數學邏輯與介面寫對。
  - 記憶體存取統一封裝在 `Matrix` 內部，日後若要替換成自製 **Arena / Memory Pool** 或提供純 C 介面（`.a` / `.so` / `.dll`），不必推翻上層演算法。
- **核心原則**：**先求對，再求快**。數值正確性全部通過驗證前，不提前進行 SIMD、多執行緒或 GPU 最佳化。

---

## 二、整體開發路線總覽（完整七階段）

下方保留最初規劃的完整藍圖，方便之後延伸時對照；看不懂的專有名詞可以直接看下一節的**名詞白話小詞典**。

| 階段 | 名稱 | 核心內容 | 狀態 |
|---|---|---|---|
| 階段 0 | 工程基盤與數值防呆 | 建置腳本、統一浮點數型別（`Scalar`）、固定種子亂數（`PCG32` / `std::mt19937_64`）、數值穩定工具、最小測試斷言、預留 `Arena / Memory Pool` 介面 | **目前範圍（v0.1）** |
| 階段 1 | 數學原語、資料管線與張量核心 | 2D `Matrix`（列優先扁平陣列）、加減乘轉置與縮減運算、極簡 CSV 讀寫、**中央差分數值微分裁判員**；進階再補 `strides` / N 維張量與廣播 | **目前範圍（v0.1，先做 2D）** |
| 階段 2 | 經典機器學習（不靠 Autograd） | 手推梯度與閉式解：線性迴歸、正規方程、邏輯斯迴歸、Softmax；後續選補 KNN、決策樹、K-Means、PCA（特徵值 / SVD）、交叉驗證 | **目前範圍（v0.1 先做線性迴歸驗收）** |
| 階段 3 | 自動微分與計算圖（Autograd / Graph） | 先寫純量版計算圖確認鏈鎖律，再升級為張量動態 DAG；以**拓撲排序**執行反向傳播、處理多分支梯度累加（`+=`），加入二進位權重存檔 | 後續（v0.3+） |
| 階段 4 | 深度學習核心模組 | `Parameter`、`Module`、`Linear`、啟動函式（ReLU / GELU / Sigmoid / Tanh）、`CrossEntropyLoss`、`SGD` / `Momentum` / `AdamW`、`Dropout`、`LayerNorm`、MLP → CNN（`im2col`）→ RNN/GRU | 後續 |
| 階段 5 | 現代架構、強化學習與推理分支 | 平行選修：(A) Transformer（Attention / `RoPE` / Causal Mask / `BPE` / `KV Cache` / 量化）；(B) 強化學習（MDP / Q-Learning / DQN）；(C) 符號搜尋與混合推理（A* / MCTS / 確定性規則核心） | 長期藍圖 |
| 階段 6 | 硬體加速與部署 | 迴圈重排（`i-k-j`）、`Tiling`、CPU `SIMD (AVX2)`、多執行緒 / OpenMP、GPU（`OpenCL` / `Vulkan Compute`）、邊緣端 `INT8` 推論、靜態／動態函式庫封裝 | 效能瓶頸時介入 |

### 精簡五步主線（對應 `roadmap.svg` 上方）
1. **基盤與 Scalar**：決定專案統一小數型別，準備數值防呆、固定種子亂數與測試巨集。
2. **Matrix 核心庫**：把二維表格攤平存進一維陣列，寫好基礎與常用矩陣操作。
3. **經典 ML 首測**：不靠計算圖，先用 `Matrix` 手寫線性迴歸「猜一條直線」，搭配數值微分驗收。
4. **計算圖 Graph**：把算式記成節點與連線，讓程式自己倒推微分（自動微分）。
5. **神經網路 DL**：用層級元件與最佳化器組裝 MLP、CNN。

### 名詞白話小詞典（先留存，遇到再查）

| 名詞 | 白話解釋 |
|---|---|
| `Scalar`（純量） | 單一數字（例如 `double` 或 `float`），專案統一用別名管理以便切換精度。 |
| `Row-major`（列優先） | 把二維表格「一橫排一橫排」接起來放進一維記憶體：`data[r * cols + c]`。 |
| `Strides`（步長） | 記錄在記憶體中「往下一列」或「往右一行」要跳幾格；有了它，轉置與切片不用真的搬資料。 |
| `Arena / Memory Pool`（記憶體池） | 先一次要一大塊記憶體，再自己切給各物件用，用完一起歸還，減少頻繁 `new` / `delete` 與碎片。 |
| `PCG32` / `xoshiro256**` | 速度快、品質好、固定種子（seed）後每次結果都相同的偽亂數產生器演算法。 |
| `GEMM` | 通用矩陣乘法（`C = α A·B + β C`）的縮寫，幾乎是 AI 運算最耗時的核心。 |
| `SVD`（奇異值分解） | 把矩陣拆成幾個更好分析的部分，常用於 PCA 降維或解不穩定線性系統。 |
| `Autograd` / `DAG` | 自動微分／有向無環圖：把算式記成沒有迴圈的流程圖，照著**拓撲排序**倒推就能自動算梯度。 |
| `im2col` | 把圖片卷積的滑動小窗攤平成矩陣，讓 CNN 可以直接複用寫好的矩陣乘法。 |
| `RoPE` | 旋轉位置編碼，讓 Transformer 知道詞語在句子裡的先後距離。 |
| `BPE Tokenizer` | 把文字切成常見子詞或符號編號的方法，方便丟進語言模型。 |
| `KV Cache` | 生成文字時把算過的中間結果存起來，避免每產生一個字就重頭重算。 |
| `INT8` 量化 | 把原本 32 位元小數壓成 8 位元整數來算，省記憶體又變快。 |
| `Tiling` / `AVX2` / `SIMD` | 把大矩陣切成小塊放進 CPU 快取（Tiling），再用一條指令同時算好幾個數字（SIMD / AVX2）。 |
| `OpenCL` / `Vulkan Compute` | 跨平台的顯卡通用運算介面（不綁定 NVIDIA CUDA，AMD 顯卡也能跑）。 |

---

## 三、`v0.1` 最基礎函式庫（`mini_ml`）詳細規格

### 3.1 範圍邊界

**本階段必做（In Scope）**：
- 統一數值型別、防呆常數與穩定數學工具
- 可重現的固定種子亂數產生器（含均勻分布、常態分布、索引洗牌）
- 完整的 2D `Matrix`（支援基礎運算、切片／變形、逐元素數學、軸向縮減、最小列向量廣播、驗證與印出）
- 中央差分數值微分裁判員（`grad_check`）
- 極簡純數字 CSV 讀寫器（匯入測試資料、匯出 `epoch, loss` 紀錄）
- 零外部相依的單元測試套組
- 端到端驗收程式：以合成資料跑通線性迴歸梯度下降

**本階段刻意不做（Out of Scope，等 `v0.1` 完工再說）**：
- 暫不做 `Graph` / `Autograd` 自動微分
- 暫不做 N 維 `Tensor` 與任意維度廣播（僅保留「矩陣 ＋ 列向量」最小廣播）
- 暫不做 `strides` 零拷貝檢視（`v0.1` 先全部回傳新 `Matrix` 降低 bug）
- 暫不做 `Arena / Memory Pool`、`SIMD (AVX2)`、多執行緒、GPU
- 暫不做行列式、反矩陣、特徵值、SVD（標記為 `v0.2` 選填）

### 3.2 建議目錄結構與編譯組態

```text
mini_ml/
├── CMakeLists.txt          # 或 Makefile
├── PLAN.md                 # 本計畫文件
├── roadmap.svg             # 路線圖 SVG
├── include/
│   └── mini_ml/
│       ├── types.hpp       # Scalar 型別、索引型別與預設常數
│       ├── math_utils.hpp  # NaN/Inf 檢查、is_close、穩定數學函式
│       ├── rng.hpp         # 固定種子亂數工具
│       ├── matrix.hpp      # 2D Matrix 宣告與介面
│       ├── grad_check.hpp  # 中央差分數值微分與誤差檢查
│       └── csv_io.hpp      # 極簡純數字 CSV 讀寫
├── src/
│   ├── matrix.cpp          # Matrix 核心實作
│   └── csv_io.cpp          # CSV 讀寫實作
├── tests/
│   ├── test_harness.hpp    # 極簡 CHECK / EXPECT_CLOSE / EXPECT_THROW 巨集
│   ├── test_math_rng.cpp   # 數值防呆與亂數測試
│   ├── test_matrix.cpp     # Matrix 全方法與邊界測試
│   └── test_grad_check.cpp # 數值微分工具測試
└── examples/
    └── demo_linear_reg.cpp # v0.1 總驗收：手寫線性迴歸「猜直線」
```

**建議編譯參數**：
- 共同基準：`-std=c++17 -Wall -Wextra -Werror`（把警告當成錯誤，提早抓型別轉換與未初始化變數）。
- Release 組態：`-O2`（或 `-O3`）。
- Debug 組態（Ubuntu / Linux / WSL 建議開啟）：`-g -O0 -fsanitize=address,undefined`（抓陣列越界、未定義行為與記憶體錯誤）。
- Windows MinGW64 注意：部分發行版不支援 AddressSanitizer，可改在 Debug 保留邊界檢查拋錯，需要時再進 Docker / Linux 跑 sanitizer 掃描。

### 3.3 核心設計決策

1. **列 / 行（Row / Col）定義統一**：
   - `rows`（列數）：由上往下的橫排數量。
   - `cols`（行數）：由左往右的直排數量。
   - 形狀記作 `(rows, cols)`；第 `r` 列第 `c` 行的索引為 `r * cols + c`（**0-based**）。
2. **浮點數精度**：
   - `using Scalar = double;` 驗證期間統一用雙精度浮點數，避免因為精度太低而誤判梯度檢查寫錯；後續確定演算法穩定再考慮切回 `float` 或做成編譯期選項。
3. **錯誤處理策略（一致且嚴格）**：
   - 索引越界（`r >= rows || c >= cols`）：拋出 `std::out_of_range`。
   - 維度不合（如 `A.cols != B.rows`、加減法形狀不同、`reshape` 總元素數不同、空矩陣執行 `max`/`mean`）：拋出 `std::invalid_argument`，錯誤訊息必須印出兩邊的形狀（例如 `"matmul shape mismatch: (2, 3) vs (4, 5)"`）。
   - 除零或對負數取 `log` / `sqrt`：視函式語意使用安全版本（`safe_div` / `safe_log`）或拋出異常，禁止默默產生無聲的 `NaN`。
4. **亂數可重現性**：
   - 所有隨機初始化與洗牌函式都**必須接收 `RNG&` 物件或明確的 `seed`**，不要在函式內部偷偷使用全域 `rand()`，確保每次跑測試都能重現相同數字。
5. **介面不回傳內部 `std::vector` 參考給演算法層依賴**：
   - 內部先存 `std::vector<Scalar> data_`，對外提供 `data()` 唯讀／可寫原始指標與 `size()`，方便日後抽換底層記憶體配置器時保持上層 API 不變。

---

### 3.4 各模組詳細規格

#### (1) `types.hpp` — 型別與數值常數
- 型別別名：
  - `using Scalar = double;`
  - `using Index = std::size_t;`
- 預設常數（以 `constexpr Scalar` 定義）：
  - `kEps = 1e-12`（防除以零、`safe_log` 下界）
  - `kDefaultRtol = 1e-6`、`kDefaultAtol = 1e-8`（浮點數比較容差）
  - `kDefaultGradH = 1e-5`（中央差分步長，驗證期用 `double` 適合 `1e-5`～`1e-6`）

#### (2) `math_utils.hpp` — 數值防呆與穩定運算
- `bool is_finite(Scalar x)`：排除 `NaN` 與 `±Inf`（封裝 `std::isfinite`）。
- `bool is_close(Scalar a, Scalar b, Scalar rtol = kDefaultRtol, Scalar atol = kDefaultAtol)`：
  - 採用標準條件：$|a - b| \le \text{atol} + \text{rtol} \cdot \max(|a|, |b|)$，同時處理接近 0 與大數值情境。
- `Scalar clamp(Scalar x, Scalar low, Scalar high)`：將數值限制在 `[low, high]`。
- `Scalar safe_div(Scalar a, Scalar b, Scalar eps = kEps)`：分母接近零時保護（例如 `std::abs(b) < eps` 時視符號補上 `eps` 或報錯，需明確寫死一種語意）。
- `Scalar safe_log(Scalar x, Scalar eps = kEps)`：`std::log(std::max(x, eps))`，避免 `log(0)` 變 `-Inf`。
- `Scalar sigmoid_stable(Scalar x)`：分段實作防溢位：
  - `x >= 0` 時算 $\frac{1}{1 + e^{-x}}$
  - `x < 0` 時算 $\frac{e^x}{1 + e^x}$
- `Scalar log_sum_exp(const std::vector<Scalar>& vals)`：先減去最大值 `m` 再計算 $m + \ln(\sum e^{v_i - m})$，防止大數值 `exp` 爆炸。

#### (3) `rng.hpp` — 固定種子亂數工具
- `class RNG`（內部可先封裝 `std::mt19937_64` 或 20 行內手寫 `PCG32` / `SplitMix64`）：
  - `explicit RNG(std::uint64_t seed = 42)`
  - `void reseed(std::uint64_t seed)`
  - `Scalar uniform(Scalar low = 0.0, Scalar high = 1.0)`：均勻分布（檢查 `low <= high`）。
  - `Scalar normal(Scalar mean = 0.0, Scalar stddev = 1.0)`：常態分布（可用標準庫 `std::normal_distribution` 或 Box-Muller；檢查 `stddev >= 0`）。
  - `void shuffle_indices(std::vector<Index>& idx)`：Fisher-Yates 洗牌，供未來切分資料集與 Mini-batch 使用。

#### (4) `matrix.hpp` / `matrix.cpp` — 核心 2D `Matrix`

**資料成員（私有）**：
- `Index rows_ = 0;`
- `Index cols_ = 0;`
- `std::vector<Scalar> data_;`（永遠維持不變式 `data_.size() == rows_ * cols_`）

**A. 建構與工廠函式**
- `Matrix()`：預設 `(0, 0)` 空矩陣。
- `Matrix(Index rows, Index cols, Scalar init = 0.0)`：建立指定形狀並填初值。
- `static Matrix zeros(Index rows, Index cols)`：全 0。
- `static Matrix ones(Index rows, Index cols)`：全 1。
- `static Matrix eye(Index n)`：單位矩陣（對角線 1，其餘 0）。
- `static Matrix from_nested(std::initializer_list<std::initializer_list<Scalar>> init)`：方便測試時直接寫 `Matrix::from_nested({{1, 2}, {3, 4}})`（檢查每一列長度一致）。
- `static Matrix from_vector(Index rows, Index cols, std::vector<Scalar> flat)`：由一維資料建立（檢查 `flat.size() == rows * cols`）。
- `static Matrix random_uniform(Index rows, Index cols, Scalar low, Scalar high, RNG& rng)`
- `static Matrix random_normal(Index rows, Index cols, Scalar mean, Scalar stddev, RNG& rng)`

**B. 資訊查詢與安全存取**
- `Index rows() const`, `Index cols() const`, `Index size() const`, `bool empty() const`
- `bool is_same_shape(const Matrix& other) const`
- `bool is_vector() const`（`rows == 1 || cols == 1`）
- `std::string shape_str() const`（例如回傳 `"(2, 3)"`，方便寫錯誤訊息）
- `Scalar& at(Index r, Index c)` / `Scalar at(Index r, Index c) const`：帶邊界檢查。
- `Scalar& operator()(Index r, Index c)` / `Scalar operator()(Index r, Index c) const`：可先轉呼叫 `at` 確保安全。
- `Scalar* raw_data()` / `const Scalar* raw_data() const`：底層連續指標（預留效能與 C 介面用）。
- `void fill(Scalar value)`：原地填值。

**C. 切片、拼接與變形（`v0.1` 均回傳新 `Matrix`）**
- `Matrix row(Index r) const`：取出第 `r` 列，回傳 `(1, cols)`。
- `Matrix col(Index c) const`：取出第 `c` 行，回傳 `(rows, 1)`。
- `void set_row(Index r, const Matrix& row_vec)`：檢查形狀 `(1, cols)`。
- `void set_col(Index c, const Matrix& col_vec)`：檢查形狀 `(rows, 1)`。
- `Matrix slice(Index r0, Index c0, Index h, Index w) const`：取出子矩陣（檢查不越界）。
- `Matrix reshape(Index new_rows, Index new_cols) const`：改變形狀（檢查元素總數相同）。
- `Matrix flatten() const`：攤平成 `(1, rows * cols)` 或 `(rows * cols, 1)`（明確在文件固定為 `(1, N)`）。
- `Matrix transpose() const`：行列互換，輸出 `(cols, rows)`。
- `Matrix T() const`：`transpose()` 簡寫別名。

**D. 逐元素運算（Element-wise）**
- `Matrix add(const Matrix& a, const Matrix& b)` 與 `operator+`
- `Matrix sub(const Matrix& a, const Matrix& b)` 與 `operator-`
- `Matrix hadamard(const Matrix& a, const Matrix& b)`（逐元素相乘，**刻意不重載 `*` 以免與矩陣乘法混淆**）
- `Matrix div_elem(const Matrix& a, const Matrix& b)`（逐元素相除，檢查分母）
- `Matrix neg() const` 與一元 `operator-`
- `Matrix add_scalar(Scalar s) const`, `Matrix scale(Scalar s) const`（支援 `m * s`、`s * m`）
- `Matrix apply(const std::function<Scalar(Scalar)>& fn) const`（泛用套用函式）
- 常用數學包裝：`abs()`, `square()`, `sqrt()`, `exp()`, `log_safe()`, `clip(low, high)`
- **最小廣播特例（專供偏差值 bias / 特徵標準化使用）**：
  - `Matrix add_row_vec(const Matrix& row_vec) const`：支援 `(N, D) + (1, D)`
  - `Matrix sub_row_vec(const Matrix& row_vec) const`：支援 `(N, D) - (1, D)`
  - `Matrix div_row_vec(const Matrix& row_vec) const`：支援 `(N, D) / (1, D)`

**E. 線性代數核心**
- `Matrix matmul(const Matrix& a, const Matrix& b)`：
  - 檢查 `a.cols() == b.rows()`，輸出 `(a.rows(), b.cols())`。
  - `v0.1` 先寫最直覺的三層迴圈（`i-j-k`），日後可切換成對快取較友善的 `i-k-j` 做效能對比。
- `Scalar dot(const Matrix& a, const Matrix& b)`：向量內積（兩者皆為向量且元素數相同）。
- `Matrix outer(const Matrix& a, const Matrix& b)`：外積 `(m, 1) × (1, n) → (m, n)`（選填）。
- `Scalar norm_l2() const`：所有元素的歐幾里得範數 $\sqrt{\sum x_i^2}$。
- `Scalar squared_norm() const`：$\sum x_i^2$（計算 MSE 或 L2 正則化常直接用到）。

**F. 縮減與軸向運算（機器學習高頻使用）**
- 全局縮減（對整張矩陣）：
  - `Scalar sum() const`
  - `Scalar mean() const`（空矩陣拋錯）
  - `Scalar min() const` / `Scalar max() const`（空矩陣拋錯）
  - `Index argmax_flat() const` / `std::pair<Index, Index> argmax_2d() const`
- 軸向縮減（**明確命名避免混淆**）：
  - `Matrix sum_rows() const`：跨各列往下壓扁，輸出 `(1, cols)`（常用於計算對 bias 的梯度 `sum(dY, axis=0)`）。
  - `Matrix sum_cols() const`：跨各行往右壓扁，輸出 `(rows, 1)`。
  - `Matrix mean_rows() const`：每一行（每個特徵）的平均，輸出 `(1, cols)`（常用於特徵標準化）。
  - `Matrix mean_cols() const`：每一列的平均，輸出 `(rows, 1)`。
  - `Matrix std_rows(bool sample = false) const`：每一行的標準差，輸出 `(1, cols)`（特徵標準化用，預設母體標準差）。

**G. 驗證與除錯輸出**
- `bool has_bad_value() const`：檢查是否含 `NaN` 或 `Inf`。
- `bool all_close(const Matrix& other, Scalar rtol = kDefaultRtol, Scalar atol = kDefaultAtol) const`：形狀相同且每格誤差都在容差內。
- `void print(std::ostream& os = std::cout, Index max_rows = 8, Index max_cols = 8, int precision = 4) const`：印出形狀與內容，大矩陣自動截斷以免洗版。

**H. 進階線性代數（標記 `[選填 / v0.2]`，不擋 `v0.1` 完工）**
- `Matrix solve(const Matrix& A, const Matrix& b)`（高斯消去或 Cholesky 分解，用於線性迴歸正規方程 $(X^T X)w = X^T y$）。
- `Matrix inverse(const Matrix& A)`、`Scalar determinant(const Matrix& A)`。

#### (5) `grad_check.hpp` — 數值微分裁判員
- **中央差分公式**（比單邊差分精確許多）：
  $$g_{\text{num}, i} = \frac{f(x + h e_i) - f(x - h e_i)}{2h}$$
- 函式介面：
  - `Matrix numerical_gradient(const std::function<Scalar(const Matrix&)>& f, const Matrix& x, Scalar h = kDefaultGradH)`：複製一份 `x`，逐一微調每一格 `+h` 與 `-h` 算出數值梯度矩陣。
  - `Scalar max_relative_error(const Matrix& analytic, const Matrix& numeric, Scalar eps = kEps)`：回傳所有元素中最大的相對誤差 $\frac{|g_a - g_n|}{\max(\text{eps}, |g_a| + |g_n|)}$。
- 備註：記得提醒使用 `x` 的副本進行微擾，並確認恢復原本的值，避免污染原始資料。

#### (6) `csv_io.hpp` / `csv_io.cpp` — 極簡純數字 CSV 工具
- `Matrix load_csv(const std::string& path, bool has_header = false, char delim = ',')`：讀取數值表格（檢查每列欄位數一致、遇非數字或檔案不存在時拋錯並附行號）。
- `void save_csv(const std::string& path, const Matrix& m, const std::vector<std::string>& headers = {})`：將矩陣或訓練紀錄（`epoch, loss`）存成 CSV。

#### (7) `tests/test_harness.hpp` — 最小測試框架
- 只需約 40 行標頭檔，提供：
  - `CHECK(cond)`：驗證布林條件
  - `EXPECT_CLOSE(a, b, rtol, atol)`：驗證浮點數相等
  - `EXPECT_THROW(stmt, ExceptionType)`：驗證非法維度／越界確實有拋出例外
  - `RUN_TEST(fn)`：統計總通過／失敗數，任何一項失敗時 `main()` 回傳非 0（方便日後接 CI）。

---

## 四、`v0.1` 待辦事項清單（逐項完成即可打勾）

### Phase A：專案骨架與基礎工具
- [ ] 建立專案資料夾與 `CMakeLists.txt`（或 `Makefile`），開啟 `-std=c++17 -Wall -Wextra -Werror`
- [ ] 設定 Debug 組態（Ubuntu 啟用 `-fsanitize=address,undefined`）與 Release 組態（`-O2`）
- [ ] 實作 `types.hpp`（`Scalar`、`Index`、`kEps`、`kDefaultRtol`、`kDefaultAtol`、`kDefaultGradH`）
- [ ] 實作 `math_utils.hpp`（`is_finite`、`is_close`、`clamp`、`safe_div`、`safe_log`、`sigmoid_stable`、`log_sum_exp`）
- [ ] 實作 `rng.hpp`（`RNG` 建構、`reseed`、`uniform`、`normal`、`shuffle_indices`）
- [ ] 實作 `tests/test_harness.hpp`（`CHECK`、`EXPECT_CLOSE`、`EXPECT_THROW`、`RUN_TEST`）

### Phase B：`Matrix` 核心結構與基礎 6 招
- [ ] 定義 `Matrix` 類別私有欄位（`rows_`、`cols_`、`data_`）與不變式
- [ ] 建構與工廠方法：預設建構、`Matrix(r, c, init)`、`zeros`、`ones`、`eye`、`from_nested`、`from_vector`、`random_uniform`、`random_normal`
- [ ] 資訊查詢與存取：`rows`、`cols`、`size`、`empty`、`is_same_shape`、`is_vector`、`shape_str`、`at`（含越界檢查）、`operator()`、`raw_data`、`fill`
- [ ] 基礎逐元素運算：`add` / `+`、`sub` / `-`、`neg` / 一元 `-`、`add_scalar`、`scale`（含左右數乘）
- [ ] 矩陣轉置：`transpose()` 與 `T()`
- [ ] 矩陣乘法與內積：`matmul(A, B)`、`dot(a, b)`
- [ ] 全局縮減：`sum()`、`mean()`

### Phase C：`Matrix` 擴充方法與軸向運算
- [ ] 切片與變形：`row`、`col`、`set_row`、`set_col`、`slice`、`reshape`、`flatten`
- [ ] 其餘逐元素運算：`hadamard`、`div_elem`、`apply`、`abs`、`square`、`sqrt`、`exp`、`log_safe`、`clip`
- [ ] 最小列向量廣播：`add_row_vec`、`sub_row_vec`、`div_row_vec`
- [ ] 範數運算：`squared_norm`、`norm_l2`
- [ ] 全局極值與索引：`min`、`max`、`argmax_flat`、`argmax_2d`
- [ ] 軸向縮減：`sum_rows`、`sum_cols`、`mean_rows`、`mean_cols`、`std_rows`
- [ ] 驗證與輸出：`has_bad_value`、`all_close`、`print`（含截斷與小數位控制）

### Phase D：數值微分裁判員與 CSV 工具
- [ ] 實作 `grad_check.hpp`（`numerical_gradient`、`max_relative_error`）
- [ ] 實作 `csv_io.hpp / .cpp`（`load_csv`、`save_csv`，含錯誤行號提示）

### Phase E：單元測試（至少涵蓋下列案例）
- [ ] **數值防呆**：`is_close` 正負與極端值、`sigmoid_stable(1000)` 與 `sigmoid_stable(-1000)` 不出現 `NaN` / `Inf`、`log_sum_exp({1000, 1001})` 不溢位
- [ ] **亂數**：相同 `seed` 產生序列完全一致；不同 `seed` 不一致；常態分布大樣本平均與標準差大致符合預期；洗牌不遺失、不重複元素
- [ ] **Matrix 邊界**：`0x0` 空矩陣呼叫 `mean`/`max` 正確拋錯；`1x1` 矩陣各運算正確；`at` 越界正確拋錯
- [ ] **Matrix 變形與切片**：`A.T().T()` 等於 `A`；非方陣 `(2, 3)` 轉置為 `(3, 2)`；`reshape` 總元素數不符拋錯
- [ ] **線性代數**：`(2, 3) × (3, 4)` 手算結果比對；`A × I == A` 與 `I × A == A`；確認一般情況 `A × B != B × A`；維度錯配正確拋錯
- [ ] **軸向縮減與最小廣播**：手算驗證 `sum_rows`、`sum_cols`、`mean_rows`、`std_rows` 的輸出形狀與數值；`(N, D) + (1, D)` 結果正確
- [ ] **數值微分**：對 $f(x) = x^2$、$f(x) = x^T A x$（或平方範數 $\|Ax - b\|^2$）驗算 `numerical_gradient` 與解析梯度誤差 `< 1e-6`
- [ ] **CSV 讀寫**：存檔後重新讀回，`all_close` 通過

### Phase F：`v0.1` 總驗收 — 手寫線性迴歸「猜直線」
- [ ] 在 `examples/demo_linear_reg.cpp` 用固定 `seed` 產生 200 筆合成資料：$y = 3x_1 - 2x_2 + 5 + \epsilon$（$\epsilon$ 為小雜訊）
- [ ] 以 `Matrix` 實作前向預測 $\hat{y} = Xw + b$（使用 `matmul` ＋ `add_row_vec`）
- [ ] 計算 MSE 損失函式 $L = \frac{1}{N} \sum (\hat{y} - y)^2$
- [ ] 手推並實作 $w$ 與 $b$ 的解析梯度，**並呼叫 `grad_check` 驗證與數值微分的相對誤差**
- [ ] 執行梯度下降迴圈更新 $w$、$b$，確認 Loss 穩定下降且參數收斂到接近 $(3, -2)$ 與 $5$
- [ ] 呼叫 `save_csv` 輸出 `loss_log.csv`（欄位：`epoch, loss`）

---

## 五、`v0.1` 完工驗收標準（Definition of Done）

全部符合以下條件，即代表 `v0.1` 穩固完工，可以放心往下一階段推進：
1. Release 與 Debug 編譯均為 **零警告、零錯誤**（`-Wall -Wextra -Werror`）。
2. 所有單元測試通過，且在開啟 AddressSanitizer / UndefinedBehaviorSanitizer（若平台支援）下**無越界、無未定義行為、無記憶體洩漏**。
3. 線性迴歸中，解析梯度與中央差分數值微分的**最大相對誤差小於 `1e-6`**。
4. 合成資料訓練收斂：學出的權重與真實值 $(3, -2, 5)$ 誤差在合理範圍內（僅受加入的雜訊 $\epsilon$ 影響），且 `loss_log.csv` 正確產出。

---

## 六、完成 `v0.1` 後的下一步（預告）

- **`v0.2`（經典機器學習擴充）**：加上高斯消去／正規方程解 `solve(A, b)` 做雙軌驗證、實作特徵標準化、`train/val/test` 切分、邏輯斯迴歸（Sigmoid + Binary Cross-Entropy）與評估指標（Accuracy / Precision / Recall / F1）。
- **`v0.3`（計算圖 `Graph` / 自動微分）**：以 `v0.1` 的 `Matrix` 為底座，實作動態 DAG 節點與拓撲排序反向傳播，正式邁入深度學習。
