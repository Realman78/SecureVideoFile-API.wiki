**Connecting to the MongoDB Atlas instance** is done using the connection string which is safely stored in the env variables as MONGO_URI:  
![image](https://user-images.githubusercontent.com/42566748/232543944-f276a55b-8540-4d74-b7e3-42b2dd2ab641.png)

**Registration Handling.** When a User sends a request to /api/auth/register, the first thing he hits is the middleware which checks if the body has the necessary fields (username, password, mail). If the request passes the middleware, the *postRegister* handler gets called. 
Firstly, we check if there is already a user with that mail or username, if yes then we return 409 (Conflict). If no users have those credentials, the password gets encrypted using bcrypt, and the User object (with its confirmation code) gets stored in the database. Now, the User has an account but isn't able to do anything because he needs to verify his mail address. The mail sending is done with "node-mailer"

**Create User:**  
![image](https://user-images.githubusercontent.com/42566748/232549653-c31dae8a-20f7-4c29-928e-37e581715f4d.png)  
![image](https://user-images.githubusercontent.com/42566748/232549734-064c793b-c0e9-4148-b185-9460d673662d.png)


**Verify User:**  
![image](https://user-images.githubusercontent.com/42566748/232548225-bef9a50b-c7c0-4a20-8178-fe29c9f6b44d.png)  


"How do I know if the user is verified and if he's allowed to use certain endpoints?" -> **Middleware**  

**Middleware** is a set of functions (or a single one) called before the API endpoint. For example, I have a "Protection" middleware that checks if the user has a token and if the data in that decoded token are valid.  

![image](https://user-images.githubusercontent.com/42566748/232548719-04c45a6e-c09b-4247-8658-b072e947ff99.png)

