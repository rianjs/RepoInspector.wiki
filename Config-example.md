Repoman config (`repoman-config.json`) example:

```json
{
  "PRConstants": {
    "GitHub": {
      "ExplicitApprovals": [
        "APPROVED"
      ],
      "ExplicitNonApprovals": [
        "CHANGES_REQUESTED",
        "COMMENTED",
        "DISMISSED",
        "PENDING"
      ],
      "ImplicitApprovals": [
        "lgtm",
        "ok to merge",
        "go ahead and merge",
        "looks good to me"
      ]
    },
    "BitBucketCloud": {
      "ExplicitApprovals": [],
      "ExplicitNonApprovals": [],
      "ImplicitApprovals": [
        "lgtm",
        "ok to merge",
        "go ahead and merge",
        "looks good to me"
      ]
    },
    "BitBucketServer": {
      "ExplicitApprovals": [],
      "ExplicitNonApprovals": [],
      "ImplicitApprovals": [
        "lgtm",
        "ok to merge",
        "go ahead and merge",
        "looks good to me"
      ]
    }
  },
  "WatchedRepositories": [
    {
      "apiToken": "hodor",
      "repositoryKind": "GitHub",
      "url": "https://github.com",
      "owner": "alex",
      "name": "nyt-2020-election-scraper",
      "mainBranch": null,
      "description": "NYT election data scraper and renderer"
    },
    {
      "apiToken": null,
      "repositoryKind": "BitBucketCloud",
      "url": "https://bitbucket.org",
      "owner": "medicalinformatics",
      "name": "mainzelliste",
      "mainBranch": null,
      "description": "Mainzelliste is a web-based first-level pseudonymization service"
    }
  ],
  "ClientConfiguration": {
    "GitHub": [
      {
        "ApiToken": "hodor",
        "Host": "https://github.com"
      }
    ],
    "BitBucketCloud": [
      {
        "ApiToken": null,
        "Host": "https://bitbucket.org"
      }
    ],
    "BitBucketServer": [
      {
        "ApiToken": "sekrit",
        "Host": "https://bitbucket.corp.firstrepublic.com"
      }
    ]
  }
}
```