### Why did you choose the frameworks and libraries you did?

**Web server library** - "Echo"

It was chosen due to simplicity. Echo contains all that could be needed at the first time and do not introduce any heavy dependencies or features like hot reload

**Package manager** - Glide

Easy to use, has ability to lock versions, pretty similar to ruby bundler, supports vendor folder

No other dependencies were introduced except standard library

### What functionality did you choose to focus on? To omit? Why?
#### implemented functions
I choose to implement 2 user-facing features like loading money and getting the products.
Aside money calculations those features are core functionality of system
#### skipped functions
Things like administration of machine, loading money and adding products were omitted as they require hardware and process knowledge. Also, authorization path of API was omitted to simplify process of interaction/

### What were your design/architecture considerations?
The main goal was to implement clean and simple structure.
So almost no dependencies, plain project structure, no DB. Due to simple task, there is no usage of Go specific features like goroutines.
Part of edge case checks like negative numbers check also was omitted.

### If you had time to continue your work and finish the vending, how would you prioritize it.
First of all, API should start to use real data coming from the database - this will help to avoid sharing objects via memory. After having that I will focus on adding auth and admin functions.
Also project will need to be covered with tests.

### What isn't clear to you?
* how to administrate vending machine
* how hardware works
* how cashback should be implemented in case it should be present

### Which assumptions are you making because of lacking information?
* User could add any amount of money - there is no restrictions for the banknotes
* After load money user could buy any amount of products one by one in case enough of money and products
* Cashback is manual and returns all money from deposit