Some users wanted to know if [mop could be used as a tool to pull market data on a punctual basis](https://github.com/mop-tracker/mop/issues/88). This would make mop, an interactive tool, behave in a non-interactive way.

While not initially opposed to it, and though there were many features that could be implemented to get the data in various interesting ways, it's not a direction we want to take mop to.

As just stated, mop itself is an interactive tool, that serves a given purpose. Repurposing it would change its nature, and what it would have become would have been incompatible with the [UNIX Philosophy](https://en.wikipedia.org/wiki/Unix_philosophy):

>* Write programs that do one thing and do it well.
>* Write programs to work together.
>* Write programs to handle text streams, because that is a universal interface.

There currently exists a set of already command-line tools, available on a variety of systems, that can accomplish all that was mentioned in the issue and then some. These tools are `curl` (available out of the box on pretty much all systems), `jq` and `mlr` (aka Miller). The latter two can be installed using your favorite package manager (e.g. `apt` on Ubuntu/Debian, [Chocolatey](https://chocolatey.org) on Windows, etc).

Using `curl` to pull the data from Yahoo! is easily done. Simply using the following URL, providing it a comma-separated list of the symbols one is interested in (no spaces in between the symbols). For example, pulling the data for Apple, Alphabet and Ford (`AAPL`, `GOOG` and `F`) would be done as such:

```console
$ curl https://query1.finance.yahoo.com/v7/finance/quote?symbols=AAPL,GOOG,F 2>/dev/null
```

> **Note**  
> The command is redirecting the error stream to null so only the raw market data is spewed to the console. In the examples provided here, the Linux way to redirect the error stream to null is going to be used: `2>/dev/null`. On Window, `2>nul` should be used instead.

The whole resulting data is not provided here, but what is returned is a dense and unformatted string of text.

To clean up this text, one suggested way would be to use [`jq`](https://stedolan.github.io/jq/). The syntax of this tool can be a bit terse and overwhelming, but it's extremely versatile, and it allows a user to manipulate JSON data in any way desired.

The possibilities of `jq` are too vast to cover here, but [the manual](https://stedolan.github.io/jq/manual/) is well written and contains detailed information about the possible usage of this tool.

One interesting way to modify the stream of data from Yahoo!, is to transform the JSON into CSV. A `jq` user posted in a [Medium post detailed explanations to transform the a JSON stream into a CSV one](https://medium.com/free-code-camp/how-to-transform-json-to-csv-using-jq-in-the-command-line-4fa7939558bf). The post is well written and the explanation of the command-line invocation and interesting. Generally, the transformation can be done using:

```console
$ jq -r '(map(keys) | add | unique) as $cols | map(. as $row | $cols | map($row[.])) as $rows | $cols, $rows[] | @csv'
```

This work when topmost JSON element is an array, which is not the case for the information returned by Yahoo!. While there might be a way to apply the aforementioned transform directly to the stream retrieved from Yahoo!, an easy way is to simply do another invocation of `jq` before to get the array required as the top most element:

```console
$ jq -r .quoteResponse.result | jq -r '(map(keys) | add | unique) as $cols | map(. as $row | $cols | map($row[.])) as $rows | $cols, $rows[] | @csv'
```

Putting this all together in a bash script could look like the following:

```bash
#!/bin/bash

if [[ $# -eq 0 ]] ; then
    >&2 echo 'You need to pass in one or more ticker symbols to get their quotes.'
    exit 0
fi

yhooFinArgs=""

for i in $@
do
    if [ "$yhooFinArgs" = "" ]; then
        yhooFinArgs=$i
    else
        yhooFinArgs=$yhooFinArgs","$i
    fi
done

curl https://query1.finance.yahoo.com/v7/finance/quote?symbols=$yhooFinArgs 2>/dev/null | \
jq -r .quoteResponse.result | \
jq -r '(map(keys) | add | unique) as $cols | map(. as $row | $cols | map($row[.])) as $rows | $cols, $rows[] | @csv'

```

Similarly, as a batch file on Windows:

```batch
@ECHO OFF

IF "%~1"=="" (
    ECHO You need to pass in one or more ticker symbols to get their quotes. 1>&2
    GOTO :eof
)

SET YHOO_FIN_ARGS=

FOR %%A IN (%*) DO call :MakeList %%A
goto YahooQuery

:MakeList
IF DEFINED YHOO_FIN_ARGS (
    SET YHOO_FIN_ARGS=%YHOO_FIN_ARGS%,%1
) ELSE (
    SET YHOO_FIN_ARGS=%1
)
goto :eof

:YahooQuery

curl https://query1.finance.yahoo.com/v7/finance/quote?symbols=%YHOO_FIN_ARGS% 2>nul | jq -r .quoteResponse.result | jq -r "(map(keys) | add | unique) as $cols | map(. as $row | $cols | map($row[.])) as $rows | $cols, $rows[] | @csv"

SET YHOO_FIN_ARGS=
```

These very simple scripts will return the data pulled from the list of items you pass in as parameters as a CSV stream. Assuming the script above is named `yqt.sh`:

```console
$ ./yqt.sh AAPL GOOG F > myquotes.csv
```

This will generate a CSV file, with all fields found on Yahoo! finance as columns and can be opened in any spreadsheet application, and the data can looked at at interacted with there. 

Another option would be to format this CSV information to display it directly in the console. This can be achieved using [Miller](https://github.com/johnkerl/miller). As `jq`, Miller is super versatile, and as for `jq`, it has a [very comprehensive documentation](https://miller.readthedocs.io/en/latest/).

A couple of usage examples of Miller:

* To display the symbol, current price and market cap:

```console
$ mlr --csv cut -o -f symbol,regularMarketPrice,marketCap myquotes.csv
symbol,regularMarketPrice,marketCap
AAPL,176.465,2879802834944
GOOG,2825.56,1862784385024
F,17.04,68232425472
```

* To pretty print, with boxes and with the market cap expressed as millions of dollars:

```console
$ ./yqt.sh AAPL GOOG F | mlr --icsv --opprint --barred --right cut -o -f symbol,regularMarketPrice,marketCap then put '$marketCap=fmtnum($marketCap/1000000,"%.2fM")'
+--------+--------------------+-------------+
| symbol | regularMarketPrice |   marketCap |
+--------+--------------------+-------------+
|   AAPL |             176.46 | 2879802.83M |
|   GOOG |            2825.56 | 1862784.38M |
|      F |              17.04 |   68232.42M |
+--------+--------------------+-------------+
```

In short, Miller allows a user to play around with your CSV in ways similar to which `jq` allows you to play around with JSON.

To state it again, with the right tools in hand, one can go much further that anything could ever be provided in `mop`. This is the UNIX Philosophy at play.
