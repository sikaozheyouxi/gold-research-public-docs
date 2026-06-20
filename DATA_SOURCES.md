# Gold Research Data Sources

Updated: 2026-06-20

This document describes the public data sources currently used or referenced by Gold Research.

本文说明 Gold Research 当前使用或引用的公开数据来源。

## 1. Gold Prices And Futures Quotes

Gold Research displays gold market prices using publicly available market-data endpoints.

Current primary market symbol:

| Symbol | Meaning | Usage |
| --- | --- | --- |
| `GC=F` | Gold futures | Live gold price, futures quote, intraday chart, daily chart, weekly chart |

The site may cache market responses for reliability and to reduce repeated upstream requests.

## 2. Currency Conversion

Gold Research uses foreign-exchange symbols to estimate local currency gold prices.

Current currency symbols:

| Symbol | Meaning | Usage |
| --- | --- | --- |
| `CNY=X` | USD/CNY exchange rate | RMB-denominated gold price conversion |
| `JPY=X` | USD/JPY exchange rate | Yen-denominated gold price conversion |
| `KRW=X` | USD/KRW exchange rate | Won-denominated gold price conversion |

Local gold prices are calculated from the USD gold price, the relevant exchange rate, and the troy ounce to gram conversion.

## 3. Key Factors

Gold Research tracks key factors related to gold prices using public economic data, primarily from FRED, the Federal Reserve Economic Data service maintained by the Federal Reserve Bank of St. Louis.

Current key-factor series include:

| Factor | FRED Series | Meaning |
| --- | --- | --- |
| U.S. 10Y real yield | `DFII10` | 10-year Treasury inflation-indexed security, constant maturity |
| Broad U.S. dollar index | `DTWEXBGS` | Trade-weighted broad U.S. dollar index |
| U.S. 10Y nominal yield | `DGS10` | 10-year Treasury constant maturity rate |
| U.S. 10Y inflation breakeven | `T10YIE` | 10-year breakeven inflation rate |
| Effective federal funds rate | `DFF` | Effective federal funds rate |
| U.S. CPI | `CPIAUCSL` | Consumer price index for all urban consumers |
| U.S. core CPI | `CPILFESL` | Consumer price index less food and energy |
| Federal Reserve balance sheet | `WALCL` | Federal Reserve total assets |
| VIX | `VIXCLS` | CBOE volatility index |
| U.S. high-yield credit spread | `BAMLH0A0HYM2` | ICE BofA U.S. high yield option-adjusted spread |
| U.S. nonfarm payrolls | `PAYEMS` | All employees, total nonfarm |
| U.S. unemployment rate | `UNRATE` | Civilian unemployment rate |

## 4. Data Processing Notes

Gold Research may normalize selected data before display. Examples:

- Some large balance-sheet values may be converted into trillions.
- Some employment values may be converted into millions.
- Changes may be displayed as basis points or percentages depending on the factor.
- Latest and previous observations may be used to show change direction.

## 5. Availability And Accuracy

Market and economic data may be delayed, cached, incomplete, revised, or temporarily unavailable. Gold Research does not guarantee uninterrupted access, real-time delivery, or perfect data accuracy.

Gold Research is not affiliated with Yahoo Finance, FRED, the Federal Reserve Bank of St. Louis, or the listed market-data providers.

Nothing in Gold Research or this repository is investment, legal, tax, or financial advice.

