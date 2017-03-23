**Welcome to Lab Assignment #9 WIKI PAGE!**   
   
Submission on 3/22/2017   

**Abstract:**   
The main aim of this application is to create a Private REST service that is Mashup of at least two public REST services.  
This private web service is used in Web Application.   

# TASK 1: Create a Private REST service that is Mashup of at least two public REST services.   
The Web Application created is the Mashup of two public REST services   

1.	Four Square API which is used in searching for Places of Interest in Kansas City.   
2.	OpenWeatherMap API which gives the current weather report in Kansas City.    
   
Initially, the server and the client are created in the Local Host 8081. When the websites run correctly on the local host, a dialogue ‘Client Server running of local host: http address’ is given in the debug window. The screenshots are provided below.   
![](https://github.com/SSDeepthiKatta/ASE_LAB-Assignments/blob/master/LAB%209/Documentation/Screenshots/a.Server%20Running.bmp)   
Fig 1. Server running on Local host.   
   
Now, on clicking the link it navigates to the web application created.    
The index page of the web application contains the welcome note and button to the home page.   
![](https://github.com/SSDeepthiKatta/ASE_LAB-Assignments/blob/master/LAB%209/Documentation/Screenshots/1.IndexPage.bmp)  
Fig 2. Index Page for the Web Application.   
  
A button is provided to search for the places and get weather of Kansas City. On clicking the button. The page navigates to the Home Page of the Web Application.   
![](https://github.com/SSDeepthiKatta/ASE_LAB-Assignments/blob/master/LAB%209/Documentation/Screenshots/2.HomePage.bmp)    
Fig 3. Home Page of the Web Application created using REST Services.   
# TASK 2: Use this private web service in your web/mobile/hybrid application.   
By Using the REST web services, the application is created in such a way that address and contact number for places search and current weather for the city are displayed on the Web Page. The details of the places like the address and contact are collected through the Four-Square API. Whereas detailed report of the current weather is taken form the OpenWeatherMap API and details are displayed in the tabular format.    
  
Now, to search for places of your interest, a dialogue is provided with a search button below it. The screenshots are provided for various search results.    
![](https://github.com/SSDeepthiKatta/ASE_LAB-Assignments/blob/master/LAB%209/Documentation/Screenshots/3.Library.bmp)   
Fig 4. Search Results for Library in Kansas City.    
   
![](https://github.com/SSDeepthiKatta/ASE_LAB-Assignments/blob/master/LAB%209/Documentation/Screenshots/5.Resto.bmp)   
Fig 5. Search Results for Restaurants in Kansas City.    
   
![](https://github.com/SSDeepthiKatta/ASE_LAB-Assignments/blob/master/LAB%209/Documentation/Screenshots/6.Stadium.bmp)   
Fig 6. Search Results for Stadiums in Kansas City.   
   
![](https://github.com/SSDeepthiKatta/ASE_LAB-Assignments/blob/master/LAB%209/Documentation/Screenshots/4.Museum.bmp)   
Fig 7. Search Results for Museums in Kansas City.   
   
The Web Pages are tested using YSlow Tool in Google Chrome Browser. The results are provided in the screenshots below.   
![](https://github.com/SSDeepthiKatta/ASE_LAB-Assignments/blob/master/LAB%209/Documentation/Screenshots/YSlow1.bmp)   
Fig 8. YSlow Grade Results for Index Page.    
   
![](https://github.com/SSDeepthiKatta/ASE_LAB-Assignments/blob/master/LAB%209/Documentation/Screenshots/YSlow1a.bmp)   
Fig 9. YSlow Statistics for Index Page.    
   
![](https://github.com/SSDeepthiKatta/ASE_LAB-Assignments/blob/master/LAB%209/Documentation/Screenshots/YSlow2.bmp)      
Fig 10. YSlow Grade Results for Home Page.   
   
![](https://github.com/SSDeepthiKatta/ASE_LAB-Assignments/blob/master/LAB%209/Documentation/Screenshots/YSlow2a.bmp)   
Fig 11. YSlow Statistics for Home Page.   
   
**References:**  
[REST API Tutorial](http://www.restapitutorial.com/)   
[RESTful Web Services Tutorial](https://www.tutorialspoint.com/restful/)   
[Four Square API](https://developer.foursquare.com/)   
[Open Weather Map API](https://openweathermap.org/api)

