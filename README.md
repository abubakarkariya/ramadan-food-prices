# ramadan-food-prices
Analysis of whether staple food prices rise more than usual going into Ramadan in Borno and Yobe States, Nigeria (2017–2026), using Python and World Food Programme data.
# Does Ramadan affect food prices in Borno and Yobe States?

## Question
Do staple food prices rise more than usual going into Ramadan?

## Data
World Food Programme food price data for Nigeria, from the Humanitarian
Data Exchange (data.humdata.org). Monthly retail prices, 2017 to 2026.

## Method
I compared each market's price change going into the main Ramadan month
with its changes in other months, using a 10% trimmed average.

## Findings
![Chart](ramadan_prices.png)

- Local rice: 3.4% going into Ramadan, 0.5% in other months.
- Sorghum: 2.6% compared with 0.9%.
- White beans and millet: small differences.
- Sugar: no extra rise.

## Limitations
Ramadan does not match calendar months exactly. Harvest seasons, inflation,
insecurity and possible data errors may also affect prices. With only
10 Ramadans, this does not prove that Ramadan causes price rises.

## Note
This was a guided project completed with AI assistance.

## How to reproduce
1. Download "Nigeria - Food Prices" (wfp_food_prices_nga.csv) from
   data.humdata.org (World Food Programme).
2. Open ramadan_food_prices.ipynb in Google Colab.
3. Upload the CSV file and run the cells in order.

## Tools
Python, pandas, matplotlib

## Author
Abubakar Sadiq Salihu, B.Sc. Computer Science, Gombe State University

