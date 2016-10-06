# Synopsis #
Otinanai has a few tricks up it's sleeve. However most are only know to it's creator.  

## Keyword selection ##
 * `foo` All keywords that contain "foo"
 * `foo -bar` all keywords that contain "foo" but don't contain "bar"
 * `foo +bar` all keywords that contain "foo" but also contain "bar". i.e. remove those that don't contain "bar"
 * `^foo` all keywords that start with "foo"
 * `bar$` all keywords that end with "bar"
 * `--alarms` all keywords that are in "alarm" state.

## Graph Types ##
 * `--merge` merges some graphs into one. Default to 3. Override with #num i.e. `--merge #5`
 * `--stack` stacks graphs into one. Default is 3 graphs. Override with #num i.e. `--stack #5`
 * `--gauge` draws some dials rather than graphs.
 * `--percentiles` draws a graph of percentiles rather than data. Note that otinanai aggregates by default, so percentiles are not entirely accurate.

## Display Options ##
 * `--dark` use dark theme.
 * `--ss` show spikes, i.e. don't filter viewable graph to 99 percentile.
 * `--ne` no events, i.e. the little red triangles. Too many on too many graphs makes the page slow.
 * `--nb` no search bar, i.e. for embedding
 * `--nd` no details (units, percentiles, types, max etc), i.e. for embedding
 * `--ng` no graphs. Creates a sortable table with min, max, percentiles etc. Fast for many graphs.
 * `--limit X` only graph X keywords, sorted by 99 percentile, highest first.
 * `--sa` show all matching graphs, even if they exceed the max per page limit. This can be sloooow. Use it with `--limit X` if you just want to see the top X graphs.
 * `--nc` no cache. Show non-cached result. (by default output is cached for tick time).
 * `--nar` no auto refresh.

## Time Range ##
Time range defaults to last 6 hours.  
 * `@24` last 24 hours
 * `@3d` last 3 days
 * `@6-12` range 6-12 hours ago
 * `@5d-10d` range 5-10 days ago
 * `@24-5d` range 24hrs to 5 days ago. Yeah, I know...

## Range comparison ##
 * `--vs 7d` current timeframe (default last 6 hrs) vs same time range 7 days ago.
 * `@3d --vs 7d` last 3 days vs same time range 7 days ago.
You get the gist of it...  

## Dashboards ##
 1. Click on dashboard name "default" which is right of dashboard to create your own dashboard.
 2. Any graph you want stored on dashboard, click on the "star" button and it will be stored to your dashboard.
 3. Click on the "dial" icon (next to dashboard name) to go to dashboard.
 4. Rearrange graphs using "move" icon
 5. Remove graph from dashboard by un-starring it

## Starred (wip) ##
 * `--togglestar` stores current search query to starred list
 * `--starred` displays "starred" queries.

## Saving units and multipliers ##
 * `--multiplier 1024` sets matching keywords values to be multiplied by 1024. Useful when the metric provided is in kb etc.
 * ex: `bandwidth --multiplier 8`
 * `--units jiffies` sets matching keywords units label.
 * ex: `bandwidth --units bits`
 * `--stored` shows a list of multiplier / units set, so you can re-set them if you've added more that match.

## Manipulating keywords ##
 * `--delete` delete matching keywords (displays "are you sure" page with list of matching keywords)
 * `--delete --force` really deletes matching keywords.
 * `--na` disables alarm checking for matching keywords.
 * `--ea` enables alarm checking for matching keywords.
 