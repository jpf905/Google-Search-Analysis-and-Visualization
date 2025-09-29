# **Google-Search-Analysis-and-Visualization**

<img width="835" height="565" alt="GoogleSearchAnalysis" src="https://github.com/user-attachments/assets/d3b9c6f6-b8fa-4439-bf85-6e2c6589bf6e" />



### **Description**
This project uses Python and Pytrends to collect and analyze Google search trend data. It explores keyword popularity, compares interest across regions, and visualizes results with clear charts and graphs. The project highlights skills in data collection, analysis, and visualization while demonstrating how search data can reveal meaningful insights into public interest.

### **Background**
Google Trends provides insights into the popularity of search queries over time and across regions. Pytrends, a Python library for the Google Trends API, enables automated retrieval and analysis of this data, making it easier to study search behavior, identify patterns, and create visualizations for deeper insights.


### **Tools Used**
*   Pytrends
*   Pandas
*   Matplotlib
*   Time


### **Procedure**
1.  Import necessary libaries and connect to Google
2.  Build a payload. I create a dataframe of the top 10 countries that seach for the term " cybersecurity defense."  I use the method **build_payload** which allows storing a list of keywords that you intend to search. 
3.  Use the **interest_over_time()** method which returns historical indexed data for when a specified keyword was searched.
4.  Use the **get_historical_interest()** method which allows me to specify period of time.
5.  Use the **interest_by_region()** method which indicates the performance of the keyword per region.
6.  Visualize the interest by region using matplotlib.pyplot.
7.  Search for related queries
8.  Use the **suggestions()** method to explore suggested keywords that can be used to filter searches on Google
