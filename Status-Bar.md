The status bar is the bottom bar present in dooit :)

The bar contains three areas:

```
+-------------------------------------------------+
| A |                                         | C |
+-------------------------------------------------+
```

You can use the `bar` variable in config to set the bar

```python
def get_status(status) -> Text:
    return Text(f" {status} ", "r " + blue)


def get_message(message) -> str:
    return " " + message


def get_clock() -> Text:
    return Text(f"{datetime.now().time().strftime(' %X ')}", "r " + cyan)


bar = {
    "A": [(get_status, 0.1)],
    "C": [(get_clock, 1), "<my_username>"],
}

```

As you can see, the `bar` is a dictionary with 3 key values\
You can leave a key if you are happy with the default implementation :)

### How it works
The sections are a list, and within that list, the items can be of the following type:
1. string
2. function
3. tuple[func, float]

if you use a string or just a function, the value/result will be calculated once which will be shown in the bar
However, in the third case, the bar will call the function every X seconds (where X is the float parameter) and the value will refresh

> **NOTE:** \
> This might be a dump implementation or whatever, I thought currently it might be the best way to implement this stuff. \
> Feel free to open an enhancement issue if you have better ideas!


### Function parameters
In the example, you can see that the user-defined functions have parameters that are different in each function\
and it might be confusing how that works which you can find [here](https://stackoverflow.com/questions/218616/how-to-get-method-parameter-names)

Currently, you can have these vars as params:

| Variable         | Description                                                            |
|------------------|:-----------------------------------------------------------------------|
| status           | current mode of the app (NORMAL, INSERT, DATE, SEARCH, SORT, K PENDING)|
| manager          | The manager class object from dooit API                                |

More vars will be added to dooit in the future!