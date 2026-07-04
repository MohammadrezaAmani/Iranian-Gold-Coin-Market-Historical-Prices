<div align="center">

#  Iranian Gold & Coin Market Historical Prices
### Numismatic Premiums, Mint-Year Dynamics & Localized Wealth Storage

[![Kaggle](https://img.shields.io/badge/Platform-Kaggle-blue?logo=kaggle)]()
[![Niche](https://img.shields.io/badge/Focus-Iranian_Seke_Market-ff6347)]()
[![Calendar](https://img.shields.io/badge/Dates-Dual_Calendar_(Jalali)-27ae60)]()
![Date](https://img.shields.io/badge/date-2026--07--04-blue)

*Deep structural data exposing the microstructure of the unique, highly liquid Iranian physical coin and gold market.*

</div>

## 📖 1. Executive Summary & Market Context
The Iranian gold market operates under a fundamentally different paradigm compared to Western gold markets. In Iran, minted coins (Seke) are not merely derivatives of global gold prices; they trade as independent, highly liquid financial instruments. Their prices are decoupled from raw melted gold due to acute supply shocks, capital flight dynamics, speculative demand, and **numismatic value** (the premium placed on specific mint years).

This dataset exposes the intricate microstructure of this Eastern market. It offers granular data on wholesale vs. retail spreads, distinct mint-year premiums (GC1 through GC22), uncut "bubble" coins, and incremental weight charts. Crucially, it is augmented with precise **Jalali (Solar Hijri) dates**, allowing researchers to analyze market behaviors around local events (e.g., Norouz, Yalda) that are invisible in standard Gregorian-based financial models.

---

## 🗂️ 2. Dataset Architecture & Exhaustive File Inventory

This dataset merges three distinct directories to provide a 360-degree view of the physical gold market:

### A. Standard Coin Denominations (`coin/`)
Tracks the primary traded coins, differentiating between wholesale (عمده) and retail (خرده) pricing, which is vital for measuring retail investor friction.
*   **Full Coin (Emami):** `retail_sekee.json`, `sekee.json`, `sekee_down.json` (Bearish underlying asset)
*   **Fractional Coins:** `retail_sekeb.json` (Half), `gc15.json` / `gc17.json` / `gc18.json` / `gc19.json` (Specific fractional weights)
*   **Gram & Quarter:** `retail_gerami.json` (Quarter Coin), `gc14.json`
*   **Uncut Coins (Rob):** `rob.json`, `rob_blubber.json`, `rob_down.json`
*   **Other Fractions:** `retail_nim.json` (1/8 Coin), `nim_blubber.json`, `sekeb_blubber.json`

### B. Raw Gold, Futures & Mint-Years (`gold-chart/`)
The most analytically valuable folder. It allows you to isolate the "pure gold" value from the "coin premium."
*   **Melted Gold:** `gold_melted_wholesale.json`, `gold_melted_transfer.json`
*   **Global/Local Futures:** `gold_futures.json`, `gold_mini_size.json`, `gold_world_futures.json`
*   **Numismatic Mint-Years (The GC Series):** `gc1.json`, `gc3.json`, `gc5.json`, `gc6.json`, `gc7.json`, `gc8.json`, `gc9.json`, `gc10.json`, `gc11.json`, `gc12.json`, `gc20.json`, `gc21.json`, `gc22.json`, `geram18.json`, `geram24.json`. *(Each year has a different supply scarcity, creating distinct price trajectories).*

### C. Parsian Coin Increments (`قیمت-سکه-پارسیان/`)
Extremely granular step-by-step pricing for Parsian coins across weight/point thresholds (from 0 to 1500), useful for micro-structure order-book analysis.
*   `سکه-پارسیان-۰-۱۰۰.json` through `سکه-پارسیان-۱-۵۰۰.json`

---

## 🧬 3. Deep Data Schema & Ingestion Logic

The JSON schema requires parsing HTML tags in the `Change%` column to determine market sentiment, alongside rigorous comma removal for Rial/dollar pricing. 

### 🛠️ Advanced Python Ingestion & Premium Calculation Engine
```python
import json
import pandas as pd
import re

class IranianGoldIngestor:
    @staticmethod
    def load_gold_data(filepath: str) -> pd.DataFrame:
        with open(filepath, 'r', encoding='utf-8') as f:
            raw = json.load(f)
            
        df = pd.DataFrame(raw['data'], columns=[
            'Open', 'Low', 'High', 'Close', 'Abs_Change', 'Pct_Change', 'Gregorian_Date', 'Jalali_Date'
        ])
        
        for col in ['Open', 'Low', 'High', 'Close', 'Abs_Change']:
            df[col] = pd.to_numeric(df[col].astype(str).str.replace(',', ''), errors='coerce')
            
        # Extract HTML class for sentiment
        df['Direction'] = df['Pct_Change'].astype(str).str.extract(r'class="(\w+)"')
        df['Pct_Change'] = pd.to_numeric(
            df['Pct_Change'].astype(str).str.replace(r'<[^>]+>', '', regex=True).str.replace('%', ''),
            errors='coerce'
        )
        df['Gregorian_Date'] = pd.to_datetime(df['Gregorian_Date'])
        return df.set_index('Gregorian_Date')

    @staticmethod
    def calculate_numismatic premium(coin_df: pd.DataFrame, melted_df: pd.DataFrame) -> pd.DataFrame:
        """Calculates the premium of a specific coin year over raw melted gold."""
        merged = coin_df.join(melted_df, lsuffix='_Coin', rsuffix='_Melted')
        merged['Premium_Abs'] = merged['Close_Coin'] - merged['Close_Melted']
        merged['Premium_Pct'] = (merged['Premium_Abs'] / merged['Close_Melted']) * 100
        return merged

# Example: Calculate the premium of a 2018 coin (GC19) over melted gold
# gc19 = IranianGoldIngestor.load_gold_data('gold-chart/gc19.json')
# melted = IranianGoldIngestor.load_gold_data('gold-chart/gold_melted_wholesale.json')
# premium_df = IranianGoldIngestor.calculate_premium(gc19, melted)
```

---

## 🔬 4. Advanced Quantitative & Scientific Applications

### A. Numismatic Premium Decay Modeling
Using the `gold-chart/` files, you can build a **multivariate regression model** to isolate the "convenience yield" and "scarcity premium" of an Emami coin over raw melted gold. By tracking how the premium of `gc1.json` (older) differs from `gc22.json` (newer), you can quantify the exact rate at which numismatic value decays or appreciates over time.

### B. Capital Flight Proxy in Sanctioned Economies
In economies facing strict financial sanctions, physical coins act similarly to offshore bank accounts—a vehicle to park liquidity outside the banking system. You can correlate spikes in the `coin/` retail vs. wholesale spread (which indicates panic retail buying) with geopolitical news cycles to create a quantitative "Capital Flight Velocity Index."

### C. Jalali Calendar Seasonality (Time-Series Analysis)
Leverage the `Jalali_Date` column to discover local market seasonality that standard Western models miss. For instance, you can apply **STL Decomposition** based on the Solar Hijri months to definitively prove the "Norouz Effect" (pre-new-year liquidity surge and gold accumulation) and build predictive models around these localized calendar anomalies.

---

## 📚 5. Rigorous Academic Citation

**BibTeX Format:**
```bibtex
@misc{amani_2024_iran_gold,
  author       = {Mohammadreza Amani},
  title        = {Iranian Gold and Coin Market Historical Prices},
  year         = {2024},
  publisher    = {Kaggle},
  url          = {https://www.kaggle.com/datasets/mohammadrezaamani/iranian-gold-coin-market-historical-prices},
  note         = {Features mint-year premiums (GC1-GC22), wholesale/retail spreads, and Jalali dates.}
}
```
**APA Format:**
> Amani, M. (2024). *Iranian Gold and Coin Market Historical Prices* [Data set]. Kaggle. https://www.kaggle.com/datasets/mohammadrezaamani/iranian-gold-coin-market-historical-prices

**MLA Format:**
> Amani, Mohammadreza. "Iranian Gold and Coin Market Historical Prices." *Kaggle*, 2024, www.kaggle.com/datasets/mohammadrezaamani/iranian-gold-coin-market-historical-prices.

---

## 👤 6. Author & Contact
**Mohammadreza Amani**  
🔗 [GitHub Profile](https://github.com/MohammadrezaAmani)  
✉️ [more.amani@yahoo.com](mailto:more.amani@yahoo.com)

---
<div align="center">

**⚖️ Disclaimer:** *This dataset is provided for educational, research, and algorithmic backtesting purposes only. While every effort has been made to ensure data quality and consistency, no guarantee is made regarding its completeness or accuracy. This dataset does not constitute financial, investment, or trading advice.*

<br>

**🙏 Acknowledgements:** *The documentation for this project was prepared with the assistance of **Zhipu AI - GLM-4.7**. AI was used to improve the writing, structure, and readability of the documentation, while the dataset, data collection, processing, validation, and maintenance were carried out by the author.*

<br>

*If this dataset saves you hours of data collection or proves useful in your research or projects, please consider giving it an ⭐ on GitHub and an ⬆️ **Upvote** on Kaggle. Your support helps keep the dataset actively maintained and regularly updated.*

</div>