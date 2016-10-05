## 1. Encode

You are given a dictionary `code` of type `[String:String]` which has values for all lowercase letters. The `code` dictionary represents a way to encode a message. For example if `code["a"] = "z"` and `code["b"] = "x"` the encoded version if `"ababa"` will be `"zxzxz"`. You are also given a `message` which contains only lowercase letters and spaces. Use the `code` dictionary to encode the message and print it.

    var code = [
        "a" : "b",
        "b" : "c",
        "c" : "d",
        "d" : "e",
        "e" : "f",
        "f" : "g",
        "g" : "h",
        "h" : "i",
        "i" : "j",
        "j" : "k",
        "k" : "l",
        "l" : "m",
        "m" : "n",
        "n" : "o",
        "o" : "p",
        "p" : "q",
        "q" : "r",
        "r" : "s",
        "s" : "t",
        "t" : "u",
        "u" : "v",
        "v" : "w",
        "w" : "x",
        "x" : "y",
        "y" : "z",
        "z" : "a"
    ]

    var message = "hello world"

Expected output for 'var message = "hello world"' would be 'ifmmp xpsme'

## 2. Decode

You are given a dictionary `code` of type `[String:String]` which has values for all lowercase letters. The `code` dictionary represents a way to encode a message. For example if `code["a"] = "z"` and `code["b"] = "x"` the encoded version if `"ababa"` will be `"zxzxz"`. You are also given a `encodedMessage` which contains only lowercase letters and spaces. Use the `code` dictionary to decode the message and print it.

 var code = [
        "a" : "b",
        "b" : "c",
        "c" : "d",
        "d" : "e",
        "e" : "f",
        "f" : "g",
        "g" : "h",
        "h" : "i",
        "i" : "j",
        "j" : "k",
        "k" : "l",
        "l" : "m",
        "m" : "n",
        "n" : "o",
        "o" : "p",
        "p" : "q",
        "q" : "r",
        "r" : "s",
        "s" : "t",
        "t" : "u",
        "u" : "v",
        "v" : "w",
        "w" : "x",
        "x" : "y",
        "y" : "z",
        "z" : "a"
    ]
    
    var encodedMessage = "uijt nfttbhf jt ibse up sfbe"

The output of the above `encoded message` should be `this message is hard to read`

## 3. Names

You are given an array of dictionaries. Each dictionary in the array contains exactly 2 keys "firstName" and "lastName". Create an array of strings called `firstNames` that contains only the values for "firstName" from each dictionary.

    var people: [[String:String]] = [
        [
            "firstName": "Calvin",
            "lastName": "Newton"
        ],
        [
            "firstName": "Garry",
            "lastName": "Mckenzie"
        ],
        [
            "firstName": "Leah",
            "lastName": "Rivera"
         ],
         [
            "firstName": "Sonja",
            "lastName": "Moreno"
        ],
        [
            "firstName": "Noel",
            "lastName": "Bowen"
        ]
    ]

    // your code here

Example:

    var people: [[String:String]] = [
        [
            "firstName": "Calvin",
            "lastName": "Newton"
        ],
        [
            "firstName": "Garry",
            "lastName": "Mckenzie"
        ],
        [
            "firstName": "Leah",
            "lastName": "Rivera"
        ],
        [
            "firstName": "Sonja",
            "lastName": "Moreno"
        ],
        [
            "firstName": "Noel",
            "lastName": "Bowen"
        ]
     ]

    // Expected Values
    firstNames = ["Calvin", "Garry", "Leah", "Sanja", "Noel"]

## 4. Full Names

You are given an array of dictionaries. Each dictionary in the array contains exactly 2 keys "firstName" and "lastName". Create an array of strings called `fullNames` that contains the values for "firstName" and "lastName" from the dictionary separated by a space.

    var people: [[String:String]] = [
        [
            "firstName": "Calvin",
            "lastName": "Newton"
        ],
        [
            "firstName": "Garry",
            "lastName": "Mckenzie"
        ],
        [
            "firstName": "Leah",
            "lastName": "Rivera"
        ],
        [
            "firstName": "Sonja",
            "lastName": "Moreno"
        ],
        [
            "firstName": "Noel",
            "lastName": "Bowen"
        ]
    ]

    // your code here

Examples:

    var people: [[String:String]] = [
        [
            "firstName": "Calvin",
            "lastName": "Newton"
        ],
        [
            "firstName": "Garry",
            "lastName": "Mckenzie"
        ],
        [
            "firstName": "Leah",
            "lastName": "Rivera"
        ],
        [
            "firstName": "Sonja",
            "lastName": "Moreno"
        ],
        [
            "firstName": "Noel",
            "lastName": "Bowen"
        ]
    ]
    
    // Expected Output
    fullNames = ["Calvin Newton", "Garry Mckenzie", "Leah Rivera", "Sonja Moreno", "Noel Bowen"]

## 5. Best Score

You are given an array of dictionaries. Each dictionary in the array describes the score of a person. Find the person with the best score and print his full name.

    var people: [[String:Any]] = [
        [
            "firstName": "Calvin",
            "lastName": "Newton",
            "score": 13
        ],
        [
            "firstName": "Garry",
            "lastName": "Mckenzie",
            "score": 23
        ],
        [
            "firstName": "Leah",
            "lastName": "Rivera",
            "score": 10
        ],
        [
            "firstName": "Sonja",
            "LastName": "Moreno",
            "score": 3
        ],
        [
            "firstName": "Noel",
            "lastName": "Bowen",
            "score": 16
        ] 
    ]

    // your code here

    // Expected Output
    var winner = "Gary Mckenzie"

## 6. Leaderboard

You are given an array of dictionaries. Each dictionary in the array describes the score of a person. Print the leaderboard in the following format:

`1. full name - score`
`2. ...`
`...`

    var people: [[String:Any]] = [
        [
            "firstName": "Calvin",
            "lastName": "Newton",
            "score": 13
        ],
        [
            "firstName": "Garry",
            "lastName": "Mckenzie",
            "score": 23
        ],
        [
            "firstName": "Leah",
            "lastName": "Rivera",
            "score": 10
        ],
        [
            "firstName": "Sonja",
            "lastName": "Moreno",
            "score": 3
        ],
        [
            "firstName": "Noel",
            "lastName": "Bowen",
            "score": 16
        ]
    ]

    // your code here

    // Expected Output
    1. Garry Mckenzie - 23
    2. Noel Bowen - 16
    3. Calvin Newton - 13
    4. Leah Rivera - 10
    5. Sonja Moreno - 3

## 7. Frequency

You are given an array of integers. Find out the frequency of each one.
The frequency of a number is the number of times it appears in the array.
Print the numbers in ascending order followed by their frequency.

    var numbers = [1, 2, 3, 2, 3, 5, 2, 1, 3, 4, 2, 2, 2]

    // your code here

    // Expected Output
    1 2
    2 6
    3 3
    4 1
    5 1