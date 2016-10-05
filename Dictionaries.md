## Encode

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

## Decode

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

## Names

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

## Full Names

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

## Best Score

