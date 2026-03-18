# Energy Load Time Series Forecasting

In this project, American Electric Power Co. (AEP) seeks to forecast the total daily energy load for the Appalachian Power Territory of AEP in order to better meet the needs of customers and prepare for operational expenses.

To address this challenge, our team developed various time series models, including: Fourier with Weekly and Yearly terms, Seasonal ARIMA, ESM Model, Fourier with Weekly terms, and Seasonal ARIMA with dummy variables. The Fourier model with both weekly and yearly terms significanly outperformed the other models, with a 6.943% MAPE, and a 4000 decrease to MAE (quite a significant decrease). Based on the MAPE and MAE of these models, our team recommends that AEP uses the Fourier model with weekly and yearly terms to forecast its customers' energy needs over time.

## Tools Used:
- R
- dplyr
- ggplot2
- tibble
- tsibble
- tidyverse
- fable
- forecast
- lubridate
- tseries
- feasts
