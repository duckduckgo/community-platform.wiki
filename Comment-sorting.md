XSlate templates retrieve sorted results from a [results callback ref made available to to templates in DDGC.pm](https://github.com/jbarrett/community-platform/blob/results-ordering/lib/DDGC.pm#L310).

An optional parameter has been added to this callback, you can add `'asc'` to the parameters of `results` to get ascending (lower -> higher / older -> newer) order results. Anything else (or nothing) will return descending order.

Default comment sort order has been set to 'asc'.