# Made by
https://github.com/j245kim **Full Stack**

https://github.com/ChoJunHee-user **Back-end**

https://github.com/happy-dragonman **Project Manager**

https://github.com/privatepeople **Back-end**

https://github.com/Pseudo-Kamita **Front-end**

# Notice
This repository has been translated into English from the original Korean project. While the demo visuals and screenshots still display Korean text, they should be easy to follow.

For security reasons, `form.py`, `.env` files, and vector DB files have not been uploaded to GitHub.

The code in this repository is for **reference purposes only**. If you wish to use it in production, please contact STFO or any of the creators mentioned above.

# How to Use STFO Financial Advisor

Your AI Financial Guide.

Leverage AI capabilities to explore possibilities ranging from various financial inquiries to actual investing.

**"Investment propensity analysis more accurate than MBTI! We find the investment strategy tailored just for you.”**😼

> ### **STFO Customer Support Help**

- STFO Advisor, its services, and its guides are all built based on a **PC web** environment.
  - A **mobile-friendly** environment will be rolled out sequentially starting from the release date of **February 21, 2025**.
- For any questions regarding STFO services, the **Customer Support center at the bottom of the website** provides the fastest and most accurate answers.

> ### **New to Financial Advisor?**

- First, please **Log In** / **Sign Up**🙏.
- Once logged in, you can use **Financial Advisor's services** **unlimitedly** without interruption😸.
  - Please note that asking irrelevant questions too frequently within a short period may result in a temporary block to conserve traffic!✋
- Learning about the characteristics of **Generative AI** and **Chatbots** beforehand will help you utilize the service even better.

> ### **What kind of questions should I ask the chat?**

# General Conversation

| Question |
| --- |
| Tell me about Nvidia leverage. |
| What is the difference between the S&P 500 and the Dow Jones Index? |
| Explain what a bull market and a bear market are. |
| How does the US CPI (Consumer Price Index) announcement affect stock prices? |
| What impact will the Fed (Federal Reserve) meeting have on the stock market? |

# Reports

| Question |
| --- |
| Summarize Apple's (AAPL) latest earnings report. |
| Show me Nvidia's (NVDA) revenue and net income trends. |
| Which companies should I watch in the semiconductor sector? |
| Create a February investment report for Nvidia. |
| Create an investment report for Netflix. |

# Investment Recommendations

| Question |
| --- |
| My investment propensity is conservative; recommend a suitable portfolio for me. |
| Tell me good stocks to invest in for the AI (Artificial Intelligence) industry. |
| Based on the report just created, tell me a good investment method for me. |
| Tell me whether it is more advantageous for me to invest in gold or stocks. |
| What investment strategy is suitable for my age (30s)? |

> ### Ask questions, get advice, and apply it to real investment decisions!

- **Ask Questions** : If you have concerns about investing, ask the AI. You can receive advice on financial markets, asset allocation, and risk management.
- **Get Advice** : The AI analyzes our database and your investment propensity to provide personalized advice.
- **Make Real Investment Decisions** : Refer to the AI's advice to build and execute your own investment strategy!

> ### **What features are available?**

STFO provides various convenience features for our users.

- **How is the investment propensity analysis applied?**
    
    We analyze users' investment propensity by applying our own optimized scoring algorithm on top of the exact same method used by South Korea's top 5 banks. The analysis results are stored in our database and are used solely as data when generating responses.
    
- **How is the latest financial data retrieved?**
    
    🕷️ We retrieve the latest financial data as follows:
    
  - 1️⃣ **Multiprocessing**
    - Creates as many processes as the **number of websites** to be crawled
    - Each process operates by taking charge of a **separate website**
  - 2️⃣ **Multithreading**
    - Each process creates **threads for each category of the website**
    - Optimizes crawling speed through parallel processing
  - 3️⃣ **Random Delay Application**
    - Prevents server overload associated with real-time data collection through appropriate delays!
  - 4️⃣ **MongoDB Storage**
    - Stores crawled news data in **MongoDB**
    - Also stores crawling log data for **tracking and error management**

- **Voice Analysis Feature**
    
    We also want to support the economic activities of vulnerable groups!
    
    Even people with visual impairments or those unfamiliar with using a keyboard can communicate via voice through our Text-to-Speech (TTS) and Speech-to-Text (STT) features!
    
  - **TTS**
        
    ![image](https://github.com/user-attachments/assets/7a71d609-808e-433c-92a5-5ea5553bd79b)
        
    The TTS feature is located to the left of the Log Out button at the top right of the screen.
        
  - **STT**
        
    ![image 1](https://github.com/user-attachments/assets/2b19e64c-742a-4194-aef7-203152058085)
        
    The STT feature is located at the bottom right of the screen.
        
- **Investment Propensity Analysis Feature**
    
    1️⃣ If you want to ask questions related to investment recommendations, you must first complete the investment propensity check. Go to the left side of the screen and click on Investment Propensity.
    
    ![image 2](https://github.com/user-attachments/assets/59f3d247-e896-410e-a902-fd08f7b04584)
    
    2️⃣ Please answer the financial survey honestly. Your answers are passed to the chatbot and are never shared with third parties.
    
    ![image 3](https://github.com/user-attachments/assets/84cfbc93-7f47-467f-91b6-39a77b11a304)
    
- **Automated Paper Trading (Mock Investment) Feature**
    
    We also provide a feature that allows users to automatically conduct paper trading.
    
    1️⃣ First, before using paper trading, you need to visit [Korea Investment & Securities](https://securities.koreainvestment.com/main/research/virtual/_static/TF07da010000.jsp) and get the following 4 items issued:
    
  - Exchange ID
  - Mock_app_key
  - Mock_app_secret
  - Account_number
    
    2️⃣ Once you have obtained the 4 items above, go to the Personal Information window, where you will find input fields.
    
    ![image 4](https://github.com/user-attachments/assets/2e42fc71-24ff-47df-86f6-06ecdcfae428)
    
    3️⃣ Enter the issued values here in the Personal Information window.
    
    ![image 5](https://github.com/user-attachments/assets/59d870af-f661-4f83-a95c-7194ae449559)
    
    4️⃣ Type "I want to trade stocks" into the prompt to navigate to the trading window.
    
    ![image 6](https://github.com/user-attachments/assets/f3edaae9-ea02-46ac-9237-8c32a59f9000)
    
    Here, you can decide the stock ticker, quantity, and whether to buy or sell.
    
    Pressing the Balance button allows you to view your current paper trading balance.
    
- **Stock Analysis Feature**
    
    Our website also provides stock statistical information so users can make their own independent judgments.
    
    📌 When you access the statistics website, a screen where you can enter a ticker will appear.
    
    ![image 7](https://github.com/user-attachments/assets/c56c24c7-9a63-4e97-8df2-7eb0379379c3)
    
    📊 The statistics website offers 3 features.
    
  - **Fama-French 5-Factor (Machine Learning!)**
        
    ![image 8](https://github.com/user-attachments/assets/6cf46199-7eb0-4082-97b4-1928efbce4e1)
        
    ### OLS Regression Analysis Result Interpretation Criteria (Summary of Key Values)
        
    ---
        
    ### **Explanatory Power of the Model**
        
    - **R-squared (Coefficient of Determination)**
      - **Description**: Explains the variance of the dependent variable accounted for by the model.
      - **Interpretation**: The closer the value is to 1, the better the model explains the data. A low value indicates a model lacking explanatory power.
        
    ---
        
    ### **Significance of the Model**
        
    - **F-statistic**
      - **Description**: An indicator that checks whether the model as a whole explains the dependent variable.
      - **Interpretation**: The model is considered statistically significant when the **P-value** of the F-statistic is 0.05 or less.
        
    ---
        
    ### **Significance of Each Coefficient**
        
    - **P-value**
      - **Description**: A value that tests whether each regression coefficient is statistically significant.
      - **Interpretation**: If the **P-value** is less than **0.05**, the corresponding coefficient is considered significant.
        
    ---
        
    ### Fama's 5 Factors (If the model's explanatory power is high)
        
    - **Mkt-RF (Market Risk Premium)**
      - The overall market return minus the risk-free rate of return.
      - **Criteria**: This value increases as market returns rise, and a **positive value** indicates an upward market trend.
    - **SMB (Small Minus Big)**
      - The return of small-cap companies minus the return of large-cap companies.
      - **Criteria**: A **positive value** means small companies outperformed large companies. Conversely, a **negative value** means large companies performed better.
    - **HML (High Minus Low)**
      - The return difference between value stocks (low P/E, low P/B) and growth stocks (high P/E, high P/B).
      - **Criteria**: A **positive value** means value stocks outperformed growth stocks.
    - **RMW (Robust Minus Weak)**
      - The return difference between companies with high profitability (robust) and low profitability (weak).
      - **Criteria**: A **positive value** means highly profitable companies recorded higher returns.
    - **CMA (Conservative Minus Aggressive)**
      - The return difference between companies with conservative investment approaches and those with aggressive investment approaches.
      - **Criteria**: A **positive value** means conservative companies achieved higher returns.
        
    ---
        
    ### Summary
        
    - **Model Validity**: Comprehensively review values such as F-statistic and P-value to determine if the model is valid.
    - **Conclusion**: Examine the 5 factors to determine how the stock behaves.
    - Ask our chatbot questions based on this assessment! You can simply input the results directly and ask the chatbot.

  - **Stock Statistical Information**
        
    We provide users with today's stock information right away.
        
    ![image 9](https://github.com/user-attachments/assets/fa78929c-687e-4fda-ab96-c3a3527ad245)
        
    **Summary of Key Values**
        
    📌 Count refers to the quantity/number of observations. 
        
    📌 Mean refers to the average value.
        
    📌 Std refers to the standard deviation.
        
    📌 High refers to today's highest price.
        
    📌 Low refers to today's lowest price.
        
  - **Graph**
        
    We provide users with a 1-year stock price graph.
        
    ![image 10](https://github.com/user-attachments/assets/6e0f66bd-c667-492e-a5de-33b79eca86a8)
        
    **Axis Labels**
        
    🗓️ Date refers to the date.
        
    💲 Price refers to the price.

> ### **Can I use it in multiple languages?**

Our AI supports multiple languages.

If you are more comfortable with English rather than Korean, you can converse in English as well.

We support a wide variety of internationally spoken languages!

> **How does Financial Advisor's AI technology work?**

Financial Advisor uses advanced AI.

When conversing with the AI, it quickly retrieves relevant information and generates well-founded answers based on financial data compiled from multiple sources.

- **Which AI model is used?**
    
    Financial Advisor uses OpenAI's GPT-4o model.
    
- **Where does the financial information come from?**
    
    We reference major South Korean economic newspapers to provide users with the latest news information:
    
  - The Korea Economic Daily (Hankyung) [https://www.hankyung.com/industry](https://www.hankyung.com/industry)
  - Maeil Business Newspaper (MK) [https://www.mk.co.kr/news/stock](https://www.mk.co.kr/news/stock)
  - Yonhap News Agency [https://www.yna.co.kr/market-plus/global-stock](https://www.yna.co.kr/market-plus/global-stock)
    
    **Disclosure Data**
    
  - SEC Annual Reports (10-K) from the past 1–2 years: [https://www.sec.gov/edgar/search/](https://www.sec.gov/edgar/search/)
    
    **Real-time Price Information**
    
  - Uses the `yfinance` library for price information and incorporates Google Search functionality for news data
  - Tavily API (Agent AI's search tool) for real-time search

> **Are my personal information and conversations safe?**

**Is it okay to discuss sensitive investment topics?**

We apply strict **security standards** to keep user information safe.

- **Robust Security System**
    
    All information **complies with the Consumer Protection Act** and is securely stored using **advanced encryption algorithms**.
    
- **Personal Information Management**
    
    Users can **view, modify, or delete** their personal information at any time.
    
    The company uses users' personal information solely for the **purpose of providing services**.
    
- **Items Stored in the STFO DB**
    
    All data is stored in **STFO's secure DB**. This includes the following information:
    
    📌 User ID
    
    📌 Password
    
    📌 Exchange ID, etc.

**Want to know more about our security details?**

If you are curious about how STFO **handles conversation data**, please 👉 check the Terms of Service!

> ### **Want to see an example of how to use Financial Advisor effectively?**

**Short video sample**

https://github.com/user-attachments/assets/076ecc00-b21f-44a0-811f-2604e1a1506d



- **STFO User Usage Example**
    
![프로세스_차트-유저_사용설명서_v2 00 drawio](https://github.com/user-attachments/assets/2c785e90-7c5a-4c6c-90d8-4ae69d5574df)
