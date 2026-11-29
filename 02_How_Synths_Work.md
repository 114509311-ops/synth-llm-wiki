# 02. 核心元件與聲音合成原理

理解合成器如何運作，可以從「訊號流動的四大核心模組」以及「不同的合成技術流派」兩個維度切入。

## 核心訊號路徑與模組元件
在典型的類比合成器中，聲音訊號會依序經過以下元件處理：

1. **振盪器（Oscillator / VCO - Voltage-Controlled Oscillator）**
   * 聲音的源頭，負責產生不同幾何形狀的基礎波形（Waveforms），例如圓潤的**正弦波（Sine Wave）**、泛音豐富的**鋸齒波（Sawtooth Wave）**、空心感的**三角波（Triangle Wave）**與**脈衝波（Pulse Wave）**。
2. **濾波器（Filter / VCF - Voltage-Controlled Filter）**
   * 如同音色的雕刻刀，負責切除或強化特定頻率。最常見的是**低通濾波器（Low-Pass Filter, LPF）**，它允許低頻通過並削弱高頻，搭配**共鳴（Resonance）**旋鈕可讓音色變得明亮尖銳或溫暖厚實。
3. **壓控放大器（Voltage-Controlled Amplifier, VCA）**
   * 控制最終輸出音訊的音量增益（Gain），決定聲音何時出現、多大聲以及何時消失。
4. **波封產生器（Envelope Generator / ADSR）**
   * 控制聲音隨時間變化的動態輪廓，由 Vladimir Ussachevsky 提出規格並由 Robert Moog 實作，包含四個階段：
     * **起音時間（Attack, A）**：按下琴鍵後，音量從零攀升到最大值的時間。
     * **衰減時間（Decay, D）**：從最高點回落到延持音量的時間。
     * **延持音量（Sustain, S）**：持續按住琴鍵時維持的音量高度（唯一設定「音量準位」而非時間的參數）。
     * **釋音時間（Release, R）**：放開琴鍵後，聲音完全消散所需的時間。
5. **低頻振盪器（Low-Frequency Oscillator, LFO）**
   * 產生人耳聽不見的超低頻波形（通常低於 20Hz），專門用來自動調變其他參數（例如微幅調變振盪器音高以製造**顫音 Vibrato**）。
* （資料來源：Wikipedia《Synthesizer》；Jeffrey Hass《Synthesis Chapter Four》；Pinch & Trocco《The Social Construction of the Early Electronic Music Synthesizer》）

## 主要聲音合成技術（Synthesis Methods）
* **減法合成（Subtractive Synthesis）**：先由振盪器產生泛音豐富的波形，再用濾波器「減去」不需要的頻率。音色溫暖飽滿，是 Moog 等經典類比合成器的核心。
* **加法合成（Additive Synthesis）**：將大量不同頻率與音量的簡單正弦波「相加」組合成複雜音色。
* **調頻合成（Frequency Modulation / FM Synthesis）**：由史丹佛大學 John Chowning 研發，利用一個「調變波（Modulator）」去快速改變另一個「載波（Carrier）」的頻率，能產生清脆、具金屬感或電鋼琴般的音色（代表機型：Yamaha DX7）。
* **波表合成（Wavetable Synthesis）**：在數位記憶體中儲存多種單週期波形，演奏時可平滑地在不同波形之間切換掃描（代表機型：PPG Wave）。
* **取樣合成（Sample-Based Synthesis）**：直接錄製真實樂器或人聲的數位音訊片段（Samples），再透過濾波器與波封改變音高與質感（代表機型：Fairlight CMI）。
* **顆粒合成（Granular Synthesis）與物理建模（Physical Modelling）**：前者將音訊切割成百分之一至十分之一秒的微小顆粒重組；後者則用數學方程式模擬真實樂器（如琴弦震動、管身共鳴）的物理結構（代表機型：Yamaha VL1）。
* （資料來源：Wikipedia《Synthesizer》；Jeffrey Hass《Synthesis Chapter Four》）

---
* **延伸閱讀**：[[00_Index]] | [[01_Early_Precursors]] | [[03_Moog_vs_Buchla]] | [[04_Digital_and_Modern]]
