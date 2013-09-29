Create named filters to wrap query filters.

Here's what google has to say: http://code.google.com/apis/analytics/docs/gdata/v3/reference.html#filters

### Examples ###

Return entries with exits counts greater than or equal to 2000

    filter :high_exits, &-> {gte(:exits, 2000)}

*&-> stand for &lambda*

Return entries with pageview metric less than or equal to 200

    filter :low_pageviews, &-> {lte(:pageviews, 200)}

Filters with dimensions

    filter :for_browser, &-> {|browser| matches(:broswer, browser)}

Filters with OR

    filter :browsers, &-> {|*browsers| browsers.map {|browser| matches(:broswer, browser)}}


## Using and Chaining Filters ##

Pass the profile as the **first** or **last** parameter into any filter.

    Exit.for_browser("Safari", profile)

Chain two filters.

    Exit.high_exits.low_pageviews(profile)

Profile gets a method for each class extended by Legato::Model

    Exit.results(profile) == profile.exit

We can chain off of that method, too.

    profile.exit.high_exits.low_pageviews.by_pageviews

Chaining order doesn't matter. Profile can be given to any filter.

    Exit.high_exits(profile).low_pageviews == Exit.low_pageviews(profile).high_exits

Be sure to pass the appropriate number of arguments matching the lambda for your filter.

For a filter defined like this:

    filter :browsers, &-> {|*browsers| browsers.map {|browser| matches(:broswer, browser)}}

We can use it like this, passing any number of arguments:

    Exit.browsers("Firefox", "Safari", profile)

## Google Analytics Supported Filtering Methods ##

Google Analytics supports a significant number of filtering options.

Here is what we can do currently:
(the operator is a method available in filters for the appropriate metric or dimension)

Operators on metrics (method => GA equivalent):

    eql     => '==',
    not_eql => '!=',
    gt      => '>',
    gte     => '>=',
    lt      => '<',
    lte     => '<='

Operators on dimensions:

    matches          => '==',
    does_not_match   => '!=',
    contains         => '=~',
    does_not_contain => '!~',
    substring        => '=@',
    not_substring    => '!@'