## Finding all non-open PRs associated with a repo
1) Get the first page: `https://bitbucket.org/!api/2.0/repositories/{repoOwner}/{repoName}/pullrequests/`
1) [Filter by `{MERGED, SUPERSEDED, DECLINED}`](https://developer.atlassian.com/bitbucket/api/2/reference/resource/repositories/%7Bworkspace%7D/%7Brepo_slug%7D/pullrequests) (the other value is OPEN) by url-encoding the query params `(state="superseded" OR state="merged" OR state="declined")` => `?q=%28state%3D%22superseded%22%20OR%20state%3D%22merged%22%20OR%20state%3D%22declined%22%29`
  * We should consider restricting `updated_on>last_check` so we're not needlessly pulling the whole history of pull requests for no reason.
  * `last_check` is an ISO-8601 DateTime or DateTimeOffset. DateTimes are assumed to be UTC unless an offset is specified.
  * Append a URL-encoded `AND updated_on>2020-11-06T14:00:00-07:00` => `AND%20updated_on%3E2020-11-06T14%3A00%3A00-07%3A00`
3) Follow `next` until it's null
3) See what we can glean from the top-level response for the `PullRequest` object, and start to fill out the properties

Combined together, the filter by closed + update results in a querystring that looks like this:
`?q=%28state%3D%22superseded%22%20OR%20state%3D%22merged%22%20OR%20state%3D%22declined%22%29AND%20updated_on%3E2020-11-06T14%3A00%3A00-07%3A00`

And in action with some results:
https://bitbucket.org/!api/2.0/repositories/medicalinformatics/mainzelliste/pullrequests?q=(state%3D%22superseded%22%20OR%20state%3D%22merged%22%20OR%20state%3D%22declined%22)AND%20updated_on%3E2020-11-06T14%3A00%3A00-07%3A00

## Getting the complete comment, commit, approval history associated with a PR number
1) Get the first page: `https://bitbucket.org/!api/2.0/repositories/{repoOwner}/{repoName}/pullrequests/{prNumber}/activity`
1) Follow `next` until it's null
1) Fill out the rest of the properties in the `PullRequest` object.