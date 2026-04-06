# New Variable Types

As previously mentioned in the derived details section, there are new variable types that are renamed and altered in various ways. The table below shows these new types and give an explantion for each as well as examples of how to use them in code.

| Variable Types | Explanation   | Code Example |
| -------------- | -----------   | ------------ |
| bag-of-holding | ArrayList variable | bag-of-holding bag1 |
| DICE | Integer Variables, all integers are random to simulate rolling dice | strength roll d20 |
| LANGUAGE | String variable | strength roll * hi * |

# bag-of-holding Functions

There are many functions that are inherent to ArrayLists, many of these are carried over to the bag-of-holding data structure within the nerd_speak language. All of these functions are listed below with examples and explanations of how they all work.

| bag-of-holding Functions | Parameters | Explanation   | Code Example |
| --------------- | ---------- | ------------- | ------------ |
| Put | bag-of-holding name, Item being added | Adds a variable into the bag-of-holding | I put * hi * in bag1 |
| Take | bag-of-holding name, Item being removed | removes a variable from the bag-of-holding | I take * hi * from bag1 |
| Show | bag-of-holding name | Print all of the items in a bag-of-holding | show items in bag1 |
| Count | bag-of-holding name | Count the amount of items in a bag-of-holding | count items in bag1 |