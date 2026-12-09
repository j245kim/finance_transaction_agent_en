Made by

https://github.com/j245kim Full Stack <br> <br> https://github.com/ChoJunHee-user Back-end <br> <br> https://github.com/happy-dragonman Project Manager <br> <br> https://github.com/privatepeople Back-end <br> <br> https://github.com/Pseudo-Kamita Front-end <br>

Important Notes

For security reasons, form.py, environment (.env) files, and vector database files have not been uploaded to GitHub. <br> The code in this repository is provided for reference purposes only. If you wish to use the service in a production environment, please contact STFO.

How to Use STFO Financial Advisor

Your AI-powered financial guide.

Explore the possibilities of finance and investment through AI-powered features, ranging from general financial questions to investment insights.

"Investment profiling more accurate than MBTI! We help you find the investment strategy that suits you best." 😼

<aside>

STFO Customer Support Guide

</aside>

STFO Advisor, its services, and this guide are all designed primarily for PC web browsers.
A mobile-friendly environment is planned to be developed gradually, starting from the official release date of February 21, 2025.
For any questions regarding STFO services, please visit the Customer Support section at the bottom of our website for the fastest and most accurate assistance.

<aside>

Are You New to Financial Advisors?

</aside>

First, please Log In or Sign Up. 🙏
Once logged in, you can enjoy unlimited access to all Financial Advisor services without interruptions. 😸
Please note that repeatedly asking unrelated questions within a short period may result in temporary restrictions to help conserve system resources. ✋
We recommend learning about the characteristics of Generative AI and Chatbots first to make the most of our service.

<aside>

What Kind of Questions Can I Ask the Chatbot?

</aside>

General Conversation
Questions
Tell me about leveraged NVIDIA ETFs.
What is the difference between the S&P 500 and the Dow Jones Industrial Average?
What are bull markets and bear markets?
How does the release of the U.S. Consumer Price Index (CPI) affect stock prices?
How might Federal Reserve (Fed) meetings affect the stock market?
Reports
Questions
Summarize Apple's (AAPL) latest earnings report.
Show me the revenue and net income trends of NVIDIA (NVDA).
Which companies should I pay attention to in the semiconductor industry?
Create an investment report for NVIDIA for February.
Create an investment report for Netflix.
Investment Recommendations
Questions
My investment profile is conservative. What kind of portfolio would be suitable for me?
Recommend some good stocks for investing in the AI (Artificial Intelligence) industry.
Based on the report you just created, what investment approach would be suitable for me?
Would investing in gold or stocks be more advantageous for me?
What investment strategy is suitable for someone in their 30s?

<aside>

Ask Questions, Get Advice, and Apply It to Real Investment Decisions!

</aside>

Ask Questions: If you have concerns about investing, ask our AI. You can receive advice on financial markets, asset allocation, risk management, and more.
Get Advice: Our AI analyzes our database and your investment profile to provide personalized recommendations.
Make Investment Decisions: Use the AI's recommendations as a reference to develop and execute your own investment strategy!

<aside>

What Features Do We Offer?

</aside>

STFO provides various convenient features to improve the user experience.

How is investment profiling applied?

We analyze users' investment profiles using a methodology similar to the one adopted by Korea's five major commercial banks, enhanced with our own optimized scoring system. The analysis results are stored in our database and are used exclusively as data when generating responses.

How do we retrieve the latest financial data?

🕷️ We collect the latest financial data using the following process:

1️⃣ Multiprocessing
Create as many processes as there are websites to crawl.
Each process is assigned to and operates independently on a specific website.
2️⃣ Multithreading
Each process creates multiple threads based on the categories of its assigned website.
Parallel processing is used to optimize crawling speed.
3️⃣ Randomized Delays
Apply appropriate delays to prevent excessive server load while collecting near-real-time data!
4️⃣ MongoDB Storage
Store crawled news data in MongoDB.
Crawling logs are also stored to enable tracking and error management.
Voice Analysis Features

We also want to support the financial activities of people who may face accessibility challenges!

Through our Text-to-Speech (TTS) and Speech-to-Text (STT) features, people with visual impairments or those who are less comfortable using a keyboard can communicate with our service using their voices!

TTS

!image

The TTS feature is located in the upper-right corner of the screen, to the left of the Log Out button.

STT

!image 1

The STT feature is located in the bottom-right corner of the screen.

Investment Profile Analysis Feature

1️⃣ If you want to ask questions related to investment recommendations, you must first complete the investment profile assessment. Go to the left-hand menu and click Investment Profile.

!image 2

2️⃣ Please answer the financial questionnaire honestly. Your responses will be provided to the chatbot and will never be shared with third parties.

!image 3

Automated Paper Trading Feature

We also provide a feature that allows users to automatically perform simulated stock trading.

1️⃣ Before using the paper trading feature, you must visit Korea Investment & Securities and obtain the following four credentials:

Exchange ID
Mock_app_key
Mock_app_secret
Account_number

2️⃣ After obtaining all four credentials, navigate to the Personal Information page, where you will find the fields for entering them.

!image 4

3️⃣ Enter the credentials you obtained into the corresponding fields on the Personal Information page.

!image 5

4️⃣ Enter "I want to trade stocks" into the prompt, and you will be redirected to the trading interface.

!image 6

Here, you can select the stock, specify the quantity, and decide whether to buy or sell.

Click the Balance button to view your current paper trading account balance.

Stock Analysis Feature

Our website also provides stock statistical information, allowing users to make their own informed investment decisions.

📌 When you access the Statistics website, you will see a screen where you can enter a stock ticker.

!image 7

📊 The Statistics website provides three main features:

Fama-French Five-Factor Model (Machine Learning!)

!image 8

OLS Regression Results: Key Metrics and Interpretation Guide
Model Explanatory Power
R-squared (Coefficient of Determination)
Description: Measures how much of the variation in the dependent variable is explained by the model.
Interpretation: A value closer to 1 indicates that the model explains the data more effectively. A low value suggests that the model has limited explanatory power.
Overall Model Significance
F-statistic
Description: Determines whether the model as a whole provides a statistically significant explanation of the dependent variable.
Interpretation: If the P-value associated with the F-statistic is 0.05 or lower, the model is generally considered statistically significant.
Individual Coefficient Significance
P-value
Description: Indicates whether each individual regression coefficient is statistically significant.
Interpretation: If the P-value is less than 0.05, the corresponding coefficient is generally considered statistically significant.
Fama-French Five Factors (When the Model Has Strong Explanatory Power)
Mkt-RF (Market Risk Premium)
Represents the overall market return minus the risk-free rate of return.
Interpretation: A positive value indicates that the stock's returns tend to move in the same direction as the market.
SMB (Small Minus Big)
Represents the return difference between small-cap companies and large-cap companies.
Interpretation: A positive value indicates that small-cap companies have outperformed large-cap companies. Conversely, a negative value indicates that large-cap companies have performed better.
HML (High Minus Low)
Represents the return difference between value stocks (low P/E and low P/B) and growth stocks (high P/E and high P/B).
Interpretation: A positive value indicates that value stocks have outperformed growth stocks.
RMW (Robust Minus Weak)
Represents the return difference between companies with high profitability (robust) and those with low profitability (weak).
Interpretation: A positive value indicates that highly profitable companies have generated higher returns.
CMA (Conservative Minus Aggressive)
Represents the return difference between companies with conservative investment policies and those with aggressive investment policies.
Interpretation: A positive value indicates that companies with conservative investment policies have generated higher returns.
Summary
Model Validity: Evaluate the F-statistic, P-value, and other relevant metrics together to determine whether the model is statistically valid.
Conclusion: Analyze the five factors to understand the characteristics and behavior of the stock.
Use your findings as a basis for asking our chatbot further questions! Simply provide the analysis results to the chatbot and ask for an interpretation.
Stock Statistical Information

We provide users with up-to-date daily stock statistics.

!image 9

Key Metrics

📌 Count represents the number of observations.

📌 Mean represents the average value.

📌 Std represents the standard deviation.

📌 High represents the highest value recorded during the day.

📌 Low represents the lowest value recorded during the day.

Graphs

We provide users with a one-year stock price chart.

!image 10

Axis Labels

🗓️ Date represents the date.

💲 Price represents the stock price.

<aside>

Can I Use the Service in Multiple Languages?

</aside>

Our AI supports multiple languages.

If you are more comfortable communicating in English rather than Korean, you can freely converse with our AI in English.

We also support a wide range of other languages commonly used around the world!

<aside>

How Does Financial Advisor's AI Technology Work?

</aside>

Financial Advisor uses advanced AI technology.

When you interact with our AI, it quickly retrieves relevant information and generates well-informed responses based on financial data collected from multiple sources.

Which AI model do you use?

Financial Advisor uses OpenAI's GPT-4o model.

Where does the financial information come from?

We provide users with the latest financial news by referencing major South Korean economic and financial news outlets.

The Korea Economic Daily (Hankyung) https://www.hankyung.com/industry
Maeil Business Newspaper (MK) https://www.mk.co.kr/news/stock
Yonhap News Agency https://www.yna.co.kr/market-plus/global-stock

Corporate Disclosure Data

SEC Annual Reports (10-K), covering approximately 1–2 years of historical data.

https://www.sec.gov/edgar/search/

Real-Time Price Information

We use the yfinance library to retrieve stock prices and financial news, along with Google Search functionality.
Tavily API (a search tool for AI agents) for real-time web searches.

<aside>

Is My Personal Information and Conversation History Safe?

</aside>

Is It Safe to Discuss Sensitive Investment Topics?

We apply strong security standards to protect our users' information.

Robust Security System

All information is stored securely using advanced encryption algorithms, in accordance with applicable consumer protection regulations.

Personal Information Management

Users can view, modify, or delete their personal information at any time.

The company uses personal information exclusively for the purpose of providing its services.

Information Stored in the STFO Database

All data is stored in STFO's secure database. This includes the following information:

📌 User ID

📌 Password

📌 Exchange ID and other related information

Want to Learn More About Our Security Policies?

If you would like to learn more about how STFO processes and handles conversation data, please refer to our 👉 Terms of Service!

<aside>

Would You Like to See an Example of How to Use Financial Advisor Effectively?

</aside>

STFO User Guide Example

!프로세스_차트-유저_사용설명서_v2 00 drawio
