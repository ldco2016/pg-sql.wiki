So how do we write SQL to automatically do this calculation for us for each individual row?

![] (https://private-user-images.githubusercontent.com/13081018/353863741-08207759-31ce-491b-a750-3a4a03b0a07c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjI0MzUzNDYsIm5iZiI6MTcyMjQzNTA0NiwicGF0aCI6Ii8xMzA4MTAxOC8zNTM4NjM3NDEtMDgyMDc3NTktMzFjZS00OTFiLWE3NTAtM2E0YTAzYjBhMDdjLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA3MzElMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwNzMxVDE0MTA0NlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWUxN2JmODI4YTM3NjljNWRkYzhhOTA2NDA4ZDA2MzEzMDgwNjk2NDc3N2FkMDQyYzFmZDlmOThlNGZmZGMwMjEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.HzTCVJJ4Qj-bwLH9lb-lB24u6eLQiMNNtD2bJSHDDTM)

We can run the following calculation:

```sql
SELECT name, population / area FROM cities;
```

So in this case we are doing a calculation. When we run this query, we get the name of each city and the population density to it.

We can use many different math operators, we can find the exponent between two columns.

With the above calculation you will get a query result with **?Column?**. This is PostgreSQL recognizing that we are doing a calculation before retrieving some data, but it does not know what to call it, we can fix that by doing the following:

```sql
SELECT
  name,
  population / area AS population_density
FROM
  cities;
```