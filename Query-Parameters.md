## Available Query Parameters ##

  * :start_date - The date of the period you would like this report to start
  * :end_date - The date to end, inclusive
  * :limit - The maximum number of results to be returned
  * :offset - The starting index
  * :sort - metric/dimension to order by

### Using #results for parameters ###

    Exit.results(profile, :start_date => 10.days.ago, :end_date => 1.day.ago) # using ActiveSupport

### Sorting ###

    # Sorts results in reverse-chronological order.
    # Assumes our Exit class has:
    #     dimensions :date, :hour
    Exit.results(profile, :sort => ['-date', '-hour'])
