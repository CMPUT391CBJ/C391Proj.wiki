1. Install Tomcat using this [video tutorial](https://www.youtube.com/watch?v=IX8xb-suzVg)  

2. Replace all instances of  
`String dbstring = "jdbc:oracle:thin:@gwynne.cs.ualberta.ca:1521:CRS";`  
 with `String dbstring = "jdbc:oracle:thin:@localhost:1525:crs";`  

3. SSH into the school computer  

4. Start tomcat on your local machine