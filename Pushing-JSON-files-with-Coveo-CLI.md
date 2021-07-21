Coveo CLI exposes various commands that allows to push correctly formatted JSON documents to Coveo Cloud PushAPI.

# Minimal document content

In it's most basic format, for a document to be considered valid by Coveo Cloud PushAPI, it needs to minimally contains a title and an URI

```json
{
   "documentId": "https://themoviedb.org/movie/268",
   "title": "Batman"
}
```

* `title` needs to be a non empty string.
* `documentId` needs to be a non empty valid URL.

# Secured content

You can push [secured content](https://docs.coveo.com/en/70) using this format: 

```json
{
  "documentId": "https://themoviedb.org/movie/268",
  "title": "Batman",
  "permissions": {
    "allowAnonymous": false,
    "allowedPermissions": [
      {
        "identity": "bob@anonymous.com",
        "identityType": "USER",
        "securityProvider": "Email Security Provider"
      }
    ],
    "deniedPermissions": [
      {
        "identity": "MarketingTeam",
        "identityType": "GROUP",
        "securityProvider": "My Security Provider"
      }
    ]
  }
}

```

* `permissions` needs to be an object with : 
    * `allowAnonymous` needs to be a boolean.
    * `allowedPermissions` and `deniedPermissions` needs to be an array with:
        * `identity` needs to be a non empty string.
        * `identityType` needs to be one of : `'UNKNOWN' or 'USER' or 'GROUP' or 'VIRTUAL_GROUP'`
        * `securityProvider` needs to be a non empty string.

# Additional important content

Some attribute are not mandatory, but recommended:

```json
{
   "documentId": "https://themoviedb.org/movie/268",
   "title": "Batman",
   "data": "Batman (1989) \n Based on the Character created by Bob Kane. \n EXT. CITYSCAPE - NIGHT \n Gotham City.  The City of Tomorrow:  stark angles, creeping shadows, dense, crowded, as if hell had erupted through the sidewalks.  A dangling fat moon shines overhead. \n At the opposite corner of the roof, some fifteen yards away... at the end of a line, a STRANGE BLACK SILHOUETTE is dropping slowly, implacably, into frame...",
   "clickableUri": "https://themoviedb.org/movie/268",
   "date": "1989-06-13T12:00:00.000Z"
}
```

* `data` is a string that contains the searchable text for this document.
* `clickableUri` can be used to set an URL that end user can use to reach the document. Can be omitted if the documentId already contains a valid clickable URL.
* `date` can be used to set the date of the document. If omitted, the current date will be used.

# Metadata

Any other metadata that you would like to push can be set as key and values on the JSON document:
```json
{
   "documentId": "https://themoviedb.org/movie/268",
   "title": "Batman",
   "poster": "https://www.themoviedb.org/t/p/w1280/tDexQyu6FWltcd0VhEDK7uib42f.jpg",
   "tagline": "Have you ever danced with the devil in the pale moonlight?",
   "summary": "The Dark Knight of Gotham City begins his war on crime with his first major enemy being the clownishly homicidal Joker, who has seized control of Gotham's underworld.",
   "actors": ["Jack Nicholson", "Michael Keaton", "Kim Basinger"],
}
```

# Multiple documents in the same file

A file can contain either one or multiple documents.

## Single document
```json
{
   "documentId": "https://themoviedb.org/movie/268",
   "title": "Batman"
}
```

## Multiple documents
```
[
  {
    "documentId": "https://www.themoviedb.org/movie/268",
    "title": "Batman",
  },
  {
    "documentId": "https://www.themoviedb.org/movie/550",
    "title": "Fight Club",
  }
]

```