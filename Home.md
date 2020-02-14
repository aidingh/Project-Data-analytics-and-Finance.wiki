## Welcome to the Project-Data-analytics-and-Finance wiki!

### In this Wiki my project will be explained in more detail. The current status of the project, what will be implemented in the future and what functions in the classes that still needs some more development time. Also my implemented classes will be explained and what functions and models they contain.

### Project structure: The project is structured with sprints, i plan one week at the time. I start with understanding the theory behind the subject and after that i make a implementation. I start with writing the functions/models in a script format and when they are functional i write the code in a object oriented format to avoid hard coding of parameters, redundancy and to be able to call all the classes from one main. All the models and code is developed in Python 3.6.

### Frameworks that is mostly used in the project is: Pandas, scikit learn, Keras, Numpy, matplotlib and others that can be found in the code.

### Project started: 2020-01-13 and have been in development to 2020-02-14
### The project have only been in development for a month but i have been working on it almost every day.
### There are many things that can be implemented in a better way but is in a good state for the short duration i have been working on it. 

### To Do: Implement more machine learning algorithms such as the Naive Bayes model, K-Means clustering, Decision Tree and cross-valuation. Also algorithmic trading is going to be implemented were iam going to try implementing a trading bot with the frameworks Zipline/Quantopian so i can do back-testing on the algorithms. 

### All classes and models are explained more in detail in the README file. The README file is written in Swedish but a English version is coming soon. Here is only a thorough explanation of what models and functions the classes contains and what they do. 

**Class Finance_Analytic_Tools:**
This class is as used for accessing finance data or any data by source and returns a dataframe. The class is used for calculating simple returns, logarithmic returns, returns of portfolios, return of indices. Also average annual returns, average daily returns depending on what return method you want to use. For example logarithmic annual returns. All the functions have the ability to be plotted with the appropriate plot type for the data that is being processed. Some models are also present in this class such a the Normal distribution model and the Black Scholes model. The code for it self might explain more. But this class is mostly used as a backbone for other classes that are implemented such as the class explained below.

**Class Finance_Investment_Risk:**
This class is used for risk analysis. This class have the ability to calculate asset risk, portfolio risks, indices risk, systematic risk and non-systematic risk on portfolios Also some utility functions exists in this class such as calculating correlation and covariance between assets and to get portfolio parameters such as portfolio volatility, varience and expected returns. There are also models implemented in this class, such as CAPM, Effient frontier for portfolio optimization. This class have also the ability to make the appropriate plot for the data being processed. The models and functions are explained in more detail in the README file.

**Class Finance_Trading_Strategy_And_Plot:**
This class is mostly used for plotting any finance data or any data you wish. But in this class the 
functionality is the goal. What i mean by that is that i can also plot indicators such as moving averages(EMAs) and be able to change the short/long windows of the averages. And for the candlestick plot i can change the candle interval, volume or any parameter i want. These plots have two purposes, one of them is for trading in shorter intervals such as day trading. The second purpose is to implement a trading strategy such a crossover strategies with the EMA´s. I have implemented such a strategy with the EMA´s were buy and sell signals are plotted for the moving averages on the asset. This only works for historic data, but gives a good indication on how the asset have been trending and can be used as a start for algorithmic trading, which is something that is going to be implemented more in this project. 

**Class Finance_Machine_Learning_Models:**
This class is used in two aspects but all models share one goal. The models such as Linear regression, SVM, and monte carlo simulation are used to forecast stock data. Closing prices, prices or any parameter that is desired to be forecasted on the stock data. But the simple linear regression is to forecast markets, and for the purpose of plotting the data in the right way, by that i mean plotting two variables and the linear regression line in a scatter plot to understand the relation of the variables and make a prediction. But any data or market is more complex than just using two features(independent and dependent variable). Because of that i have implemented a multivariate regression to be able to use more variables. All functions have the ability to do the make the appropriate plots, such as correlation matrix plots, scatter plots and much more. This class is a bit messy because of the functions containing the prepossessing for the models. In the future they will be moved to another class. There is also a function for evaluation for the models, but can be implemented further. 

**Class Finance_Neural_Nets:**
This class is used for forecasting asset data but with neural networks. In my project RNN and RNN-LSTM is used. Why these types of neural networks are used is explained more in the README file. This class is implemented to be able to add as many models you want and to change the hyper parameters before starting the training, evaluation and predictions. Important things to notice is that the activation functions, cost functions and methods for avoiding under/over fitting can also be implemented as the hyper parameters are. So they dont need to be changed in the functions and can be changed in the main before execution.



