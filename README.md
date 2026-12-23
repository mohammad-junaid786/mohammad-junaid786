<img src="./art/studio.svg" width="100%" alt="Mohammad Junaid | Data Analyst | Tikamgarh, India | Available for work">

<p align="center"><a href="https://mohammadjunaid-portfolio.vercel.app"><img src="./art/portfolio.svg" width="32%" alt="portfolio"></a> <a href="https://www.linkedin.com/in/mj-mohammad-junaid/"><img src="./art/linkedin.svg" width="32%" alt="linkedin"></a> <a href="mailto:mjmohammadjunaid10@gmail.com"><img src="./art/email.svg" width="32%" alt="email"></a></p>

<a href="https://github.com/mohammad-junaid786/E-Commerce-Sales-and-Customer-Analytics-Project"><img src="./art/retail.svg" width="100%" alt="E-commerce analytics | SQL  /  ONLINE RETAIL II | I traced returns and repeat purchases across over a million rows of retail data."></a>

<a href="https://github.com/mohammad-junaid786/SQL-Data-Warehouse-Project"><img src="./art/warehouse.svg" width="100%" alt="SQL data warehouse | SQL SERVER  /  ETL | I combined CRM and ERP records in a star schema for sales, customer and product reports."></a>

<a href="https://github.com/mohammad-junaid786/gtm-os"><img src="./art/gtm.svg" width="100%" alt="GTM-OS | OPEN SOURCE  /  PRODUCT DESIGN | I built a workspace for planning growth experiments and designed its brand, interface and website."></a>

<a href="https://doi.org/10.55248/gengpi.6.0425.1647"><img src="./art/paper.svg" width="100%" alt="Published research | SPSS  /  SURVEY ANALYSIS | We studied what makes people book home services online using 100 survey responses."></a>

<img src="./art/lab.svg" width="100%" alt="The Explorer Lab | I make short documentaries about science and technology.">

<details>
<summary><b>Behind the numbers · How I count an order</b></summary>

One invoice can include five products. That’s five rows, but only one order. In Online Retail II, cancelled invoices also start with C. Here’s a simplified version of my SQL.

```sql
SELECT COUNT(DISTINCT invoice_no) AS completed_orders
FROM transactions
WHERE invoice_no NOT LIKE 'C%';
```

For net revenue, I keep the negative entries so that returns and cancellations reduce the total.

</details>

<details>
<summary><b>About me · Background, tools and what I’m looking for</b></summary>

I studied business administration at Lovely Professional University, with a focus on business analytics and research. I enjoy figuring out why two reports disagree, then building something that makes the answer easy to see.

- **Data** · SQL Server, Python, pandas, NumPy, Excel, Tableau and SPSS
- **Design and development** · Figma, Next.js, Tailwind CSS and Git
- **Open to** · Data analyst, business analyst, research analyst and BI roles

[Explore GTM-OS](https://gtm-os-website.vercel.app/) · [All repositories](https://github.com/mohammad-junaid786?tab=repositories) · [Get in touch](mailto:mjmohammadjunaid10@gmail.com)

</details>
