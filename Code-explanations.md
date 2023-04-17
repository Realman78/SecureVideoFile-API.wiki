**Connecting to the MongoDB Atlas instance** is done using the connection string which is safely stored in the env variables as MONGO_URI:
![image](https://user-images.githubusercontent.com/42566748/232543944-f276a55b-8540-4d74-b7e3-42b2dd2ab641.png)

**Registration Handling.** When a User sends a request to /api/auth/register, the first thing he hits is the middleware which checks if the body has the necessary fields (username, password, mail). If the request passes the middleware, the *postRegister* handler gets called. 
Firstly, we check if there is already a user with that mail or username, if yes then we return 409 (Conflict). If there are no users with those credentials, the password gets encrypted using bcrypt and the User object (with its confirmation code) gets stored in the database. Now, the User has an account but isn't able to do anything because he needs to verify its mail address. The mail sending is done with "node-mailer"

**Create User:**
`const postRegister = async (req: Request<{}, {}, { username: string, password: string, mail: string }, {}>, res: Response) => {
    try {
        let { username, password, mail } = req.body

        const mailTaken = await User.exists({ mail: mail.toLowerCase() })
        if (mailTaken) {
            return res.status(409).send({ message: 'E-mail already in use.' })
        }
        const usernameTaken = await User.exists({ username: username.toLowerCase() })
        if (usernameTaken) {
            return res.status(409).send({ message: 'Username taken.' })
        }

        const encryptedPassword: string = await bcrypt.hash(password, 10)
        const timestamp: number = new Date().getTime()
        const confirmationCode: string = jwt.sign({ mail, timestamp }, process.env.TOKEN_KEY as string)

        const userBody: UserBody = {
            username, password: encryptedPassword, mail: mail.toLowerCase(), confirmationCode, confirmationCodeExpiresAt: moment().add(1, 'hour').toDate()
        }

        const user: IUser | null = await User.create(userBody)

        sendConfirmationEmail(username, mail, confirmationCode)

        const token = jwt.sign({
            userId: user._id,
            mail,
            username,
            status: user.status
        }, process.env.TOKEN_KEY as string, { expiresIn: '30d' })

        res.status(201).json({
            userDetails: {
                mail: user.mail,
                token,
                username: user.username,
                _id: user._id
            },
        })

    } catch (e: any) {
        console.log(e)
        return res.status(500).send({ message: "Error occured. Please try again.", error: e.message })
    }
}`

**Verify User:**
`const verifyUser = async (req: Request<{ code: string }, {}, {}, {}>, res: Response) => {
    try {
        if (!req.params.code) return res.status(400).send({ message: 'No code provided.' })
        const user: IUser | null = await User.findOne({ confirmationCode: req.params.code })

        if (!user) {
            return res.status(400).json({ message: 'Invalid or expired confirmation code' });
        }
        await user.updateOne({status: "Active"})
        return res.status(200).send({ message: 'User verified successfully. Please log in.' })
    } catch (e: any) {
        console.log(e)
        return res.status(500).send({ message: "Error occured. Please try again.", error: e.message })
    }
}`

"How do I know if the user is verified and if he's allowed to use certain endpoints?" -> **Middleware**

**Middleware** is a set of functions (or a single one) which gets called before the actual API endpoint. For example, I have a "Protection" middleware which checks if the user has a token, and if the data in that decoded token are valid.

`export const protect = async (req: Request<{}, {}, { token: string }, { token: string }>, res: Response, next: NextFunction) => {
    let token: string | undefined = req.headers["authorization"] || req.body.token || req.query.token;
    if (!token) {
        return res.status(403).send({ message: "A token is required for authentication." });
    }

    try {
        token = token.split(' ')[1]
        const decoded = jwt.verify(token, process.env.TOKEN_KEY as string);
        req.user = decoded as decodedUser
        if (req.user.status !== "Active") {
            return res.status(401).send({ message: "Pending Account. Please Verify Your Email." })
        }
    } catch (err) {
        return res.status(401).send({ message: "Invalid Token." });
    }

    return next();
}`