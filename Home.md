Welcome to this Wiki dedicated to the Ichimoku Analyst Framework.

My intent is to have a framework for analyzing how efficient can be the use of the Ichimoku Kinko Hyo system.


**Targeted audience**

This framework will be useful for Ichimoku Kinko Hyo analysts. It will save you a lot of time. It can scan thousands of Crypto assets in all the available timeframes of any Crypto Exchange.

For example, you can use it to scan for all the assets from Binance that are currently getting over their Kumo cloud.
You can also use it to scan for all the assets that have got over their Kumo cloud and that are still over it.
You can also scan for all the assets that are getting over their Kijun sen, or have got over their Kijun sen.
You can do the same but in a downtrend perspective (assets that are currently getting under their Kumo cloud etc... etc...).
You can use options such as : 
- Scan for assets that have their Chikou Span over or under all their Ichimoku Levels (SSA, SSB, Kijun, Tenkan, Low Price).
- Scan for assets that have their current price over or under all their Ichimoku Levels.

There are many combinations. Sure that you will find the one that will make you millionnaire ;)


**The main components of the ICHIMOKU ANALYST FRAMEWORK**

The main components of this framework are actually : 
* The Ichimoku Kinko Hyo scanner (INELIDA Scanner) : ./Binance-and-FTX-API-Work/CCXT_ICHIMOKU/Ichimoku2022_Multithreaded.py
* The results aggregator : ./Binance-and-FTX-API-Work/CCXT_ICHIMOKU/analyze-scan-results.py

INELIDA Scanner produces its final results files in the following folder : ./Binance-and-FTX-API-Work/CCXT_ICHIMOKU/ScanResults

The results aggregator consumes the results file that are in ./Binance-and-FTX-API-Work/CCXT_ICHIMOKU/ScanResults
And produces its result file in : ./Binance-and-FTX-API-Work/CCXT_ICHIMOKU/ScanResultsAnalyzer



DRAFT (SYNTHESE) :

Meilleures évols pour BINANCE :

PROCESSING 202211012305_scan_binance_usdt_hgotc_cvup_pvup.txt

PROCESSING 202210311607_scan_binance_usdt_hgotk_cvup_pvup.txt

PROCESSING 202211012128_scan_binance_usdt_hgotc_pvup.txt

PROCESSING 202210310055_scan_binance_usdt_hgotk_pvup.txt

PROCESSING 202210311519_scan_binance_usdt_hgotk_cvup.txt

PROCESSING 202210310631_scan_binance_usdt_gotk.txt


Meilleures évols pour BYBIT :

PROCESSING 202210301418_scan_bybit_usdt_gotc_cvup.txt

PROCESSING 202210301611_scan_bybit_usdt_hgotk_cvup_pvup.txt

PROCESSING 202211011459_scan_bybit_usdt_hgotc_cvup_pvup.txt

PROCESSING 202210310232_scan_bybit_usdt_gotk_cvup_pvup.txt

PROCESSING 202210310926_scan_bybit_usdt_gotk_cvup_pvup.txt

PROCESSING 202210301848_scan_bybit_usdt_gotk_cvup_pvup.txt

PROCESSING 202211011420_scan_bybit_usdt_hgotc_pvup.txt

PROCESSING 202211012011_scan_bybit_usdt_hgotc_cvup.txt

PROCESSING 202211012031_scan_bybit_usdt_hgotc_cvup_pvup.txt


Meilleures évols pour GATEIO :

PROCESSING 202211012011_scan_gateio_usdt_gotc_cvup_pvup.txt

PROCESSING 202210300427_scan_gateio_usdt.txt (mais beaucoup trop d'assets)

	[1m 4h 8h 1d].....................................5101.08%    MASK;DARK;MPH				MEILLEUR GROUPE D'ASSETS

PROCESSING 202210300718_scan_gateio_usdt.txt (mais beaucoup trop d'assets)					

	[1m 5m 1h 4h 8h 1d]...............................5056.10%    FXS;MPH					MEILLEUR GROUPE D'ASSETS

	[1m 5m 15m 30m 1h]................................36.56%    PROS;MAPS;MAT;BSCPAD;UPI	MEILLEUR GROUPE JUSTE APRES

PROCESSING 202210291232_scan_gateio_usdt.txt

	[30m 1h 4h 8h 1d].................................2544.33%    FXS;STOS;MPH;TOKE			MEILLEUR GROUPE D'ASSETS

	[10s 1h 4h 8h 1d].................................80.45%    MASK						MEILLEUR GROUPE JUSTE APRES

PROCESSING 202210310907_scan_gateio_usdt_gotc_cvup_pvup.txt

