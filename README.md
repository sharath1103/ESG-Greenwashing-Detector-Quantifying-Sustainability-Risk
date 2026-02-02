# ESG Greenwashing Detector: Quantifying Sustainability Risk

# Executive Summary
In the 2026 FinTech landscape, "Greenwashing"—making misleading environmental claims—is a major regulatory and investment risk. This project develops an Automated NLP Audit Engine that identifies discrepancies between a company's internal sustainability claims and external real-world incidents.

By quantifying the gap between "Stated Goals" and "Actual News," this tool provides a "Green-to-Gray" integrity scale to help investors mitigate ESG risk.

# The Data Pipeline
The project follows a cloud-native end-to-end workflow

**1.** **Ingestion**: Scraped corporate reports and news headlines using BeautifulSoup.

**2. Storage**: Managed unstructured text data in Supabase (PostgreSQL) via REST API.

**3. Analytics (NLP)**: Utilized TextBlob for sentiment analysis and a custom Python algorithm to calculate the Discrepancy Score ($Claim\_Sentiment - News\_Sentiment$).

**4. Visualization**: Built an interactive Power BI Dashboard to isolate high-risk "Greenwashers".

# Key Metrics & Logic

**Discrepancy Score**: Measured on a scale of -2 to +2. A score $>0.5$ triggers a "High Risk" flag.

**Buzzword Penalty**: Added weighted risk for "fluff" keywords (e.g., "carbon-neutral," "eco-friendly") when paired with negative news sentiment.

**Integrity Labels**: Green: Authentic alignment between claims and reality.
Gray: Significant discrepancy (Potential Greenwashing).

# Key Insights

**Sector Volatility**: The Energy sector showed the highest discrepancy, with "Net-Zero" claims frequently contradicted by carbon leak reports.

**Materiality Gap**: 30% of analyzed companies utilized positive marketing language while news reports indicated active labor disputes or environmental violations.
