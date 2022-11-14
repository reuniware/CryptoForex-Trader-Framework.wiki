Ichimoku2022_Multithreaded_2.py

Despite its name, it is not doing the same thing as Ichimoku2022_Multithreaded.py

I should rename it but for now I let it named as is.

This component is more trading oriented.

Example of use : 
python Ichimoku2022_Multithreaded_2.py -e binance -f *usdt -tf 1d,4h,2h,1h,15m,5m -l -up -down

In this case, it will scan for assets that are : 
- Having their price and chikou span above all their other Ichimoku levels
- Or Having their price and chikou span below all their other Ichimoku levels
- In the specified timeframes, here : 1d, 4h, 2h, 1h, 1h, 15m, 5m
- On Binance Exchange

