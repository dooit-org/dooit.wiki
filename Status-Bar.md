The status bar is the bottom bar present in dooit :)

The bar contains three areas:

```
+-------------------------------------------------+
| A |                   B                     | C |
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
    "A": [get_status],
    "B": [get_message],
    "C": [get_clock, "<my_username>"],
}

```

As you can see, the `bar` is a dictionary with 3 key values\
You can leave a key if you are happy with the default implementation :)

### How it works
Each key has a list that can either contain a function or a simple static value that gets converted to a string! \
Each function will be called every 1 second to update its value

### Function parameters
In the example, you can see that the user-defined functions have parameters that are different in each function\
and it might be confusing how that works which you can find [here](https://stackoverflow.com/questions/218616/how-to-get-method-parameter-names)

Currently, you can have these vars as params:

| Variable         | Description                                                            |
|------------------|:-----------------------------------------------------------------------|
| status           | current mode of the app (NORMAL, INSERT, DATE, SEARCH, SORT, K PENDING)|
| message          | If there is any message that is being emitted in the bar               |

More vars will be added to dooit in the future!