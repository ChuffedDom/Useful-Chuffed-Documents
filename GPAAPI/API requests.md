## Usage
The Crooned API is a quick and easy scan of a single webpage to find errors and bad practice that can provide a basis of recommendations and fixes to improve conversions on page. 

This is accomplished in three principles. 
1. **Accessibility**. This ensures that all users, including those with disabilities (15% of people), can fully interact with and navigate a website. 71% of people living with disabilities bounce on a web page that doesn't meets their needs.
2. **Tooling**. This looks for tools that help to manage pages and make decisions.
3. **Search Engine Optimisation**. This is to ensure all options are compliant for Google's best practices, and for sharing to platforms. 
### Request

| Parameter | Description                                                                                                                                                         |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `URL`     | The URL of the page to be scanned.                                                                                                                                  |
| `scope`   | Sent as a list of scopes available in this documentation, or `all` to run all available scopes.                                                                     |
| `verbose` | *Optional*. Send as set to `true` to receive a list of items that are the results of the scope. If the scope does not have a list, then `verbose` is not available. |
**Example**
```bash
curl -X POST "http://localhost:8080/run-tests/" \
-H "Content-Type: application/json" \
-d '{"URL": "https://chuffed.solutions", "scope": ["all"], "verbose": true}'
```
### Response

| Response          | Description                                                                                                                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `URL`             | The URL of the web page scanned.                                                                                                                                                                 |
| `results`         | The outcome of the tests as scope and result. If `verbose: true` then a list of items and results make up the response.                                                                          |
| `results:scope`   | The scope in that was used the test the web page.                                                                                                                                                |
| `results:result`  | The overall pass or fail of the above test.                                                                                                                                                      |
| `results:reason`  | A descriptive explanation of the result above.                                                                                                                                                   |
| `results:details` | If `verbose: true` was sent in the request, then a list of key-value pairs as item that was tested, and result of either pass or fail in line with the reason above and the documentation below. |
**Example**
```json
{
  "URL": "https://sunshinevinyl.co/",
  "results": [
    {
      "scope": "alt-text-for-images",
      "result": "fail",
      "reason": "missing or empty alt attribute",
      "details": {
        "https://sunshinevinyl.co/cdn/shop/files/cream_logo.png": "pass",
        "https://sunshinevinyl.co/cdn/shop/files/store.jpg": "fail",
      }
    },
    {
      "scope": "meta-description-length",
      "result": "fail",
      "reason": "meta description tag is missing"
    },
    {
      "scope": "meta-open-graph",
      "result": "fail",
      "reason": "missing or empty Open Graph meta tags",
      "details": {
        "og:url": "pass",
        "og:type": "pass",
        "og:title": "pass",
        "og:description": "pass",
        "og:image": "fail"
      }
    }
  ]
}
```
## Alt Text on Images
Screen readers are the most common form of accessibility tooling. To get dictation of an image to user, the alt attribute needs to be present and filled with text that is appropriately descriptive. 

**Example in HTML** 
```html
<img src="example.jpg" alt="A scenic view of mountains during sunset" />
```

Check all img tags of a site with the following request
##### POST
`https://crooned-service-202319074328.europe-west2.run.app/run-tests/`
###### Body
```json
{
  "URL":"https://chuffed.solutions", 
  "scope": ["alt-text-for-images"], 
  "verbose": true
}
```

Without a parameter of `verbose: true` then the response will just state a `fail`, at least image has no alt text on at least one image, or `pass` i.e. all images have alt text. 

With `verbose: true` then in the response will include a list of all images, as URLs and `pass` for when an alt tag is present and contains a string, and `fail` for when either is missing. 
## Meta Description 
Having a meta description between 50-160 characters is important for SEO because it provides a concise summary of the webpage's content, which search engines may display in the search results. A well-crafted meta description can significantly improve the click-through rate (CTR), as it helps users quickly understand what the page is about and whether it's relevant to their search query. If the description is too short, it may not fully convey the page's value, and if it's too long, it might get truncated, reducing its effectiveness.

**Example in HTML**
```html
<meta name="description" content="Explore the best hiking trails in the Rocky Mountains with detailed maps, photos, and tips for all skill levels." />
```

Check a site's meta description length with the following request. 
##### POST
`https://crooned-service-202319074328.europe-west2.run.app/run-tests/`
###### Body
```json
{
  "URL":"https://chuffed.solutions", 
  "scope": ["meta-description-length"], 
}
```

This will return a `fail` response if the description is under 50 characters or over 160, and respond `pass` if between these 2 values. This call does not accept `verbose: true`.
## Meta Open Graph
Open Graph tags are used when sharing on social media and messaging apps. It is the quick preview that you see when someone send a link to you. This is important for the advocacy of your site to encourage people to click on it and visit.

**Example in HTML**
```html
<meta property="og:url" content="https://doms-weeknot.es/" />
<meta property="og:type" content="website" />
<meta property="og:title" content="Dom&#039;s Weeknotes" />
<meta property="og:description" content="What Dom has been up to this week" />
<meta property="og:image" content="https://thumbs2.imgbox.com/cb/23/XYKDX03m_t.jpeg" />
```

Check all meta Open Graph tags of a site with the following request
##### POST
`https://crooned-service-202319074328.europe-west2.run.app/run-tests/`
##### Body
```json
{
  "URL": "https://sunshinevinyl.co",
  "scope": ["meta-open-graph"],
  "verbose": true
}
```

Without a parameter of `verbose: true` then the response will just state a `fail`, if any of the tags of url, type, title, description, or image are empty or missing.

With `verbose: true` then in the response will include a list of all tags as above and `pass` for when the tag is present and contains a string, and `fail` for when either is missing. 
## Accessible Links
Every link on a page needs to go somewhere, either an external page, an internal page, or a position on the page. Ensuring that links have a clear and specific destination is crucial for accessibility because it helps users, especially those using screen readers or other assistive technologies, understand where the link will take them. Descriptive link text provides context, allowing users to make informed decisions about whether to follow the link. This clarity improves navigation and the overall user experience for people with visual impairments or cognitive disabilities.

**Example in HTML**
```html
<a href="https://www.example.com/accessibility-guide">Read our Accessibility Guide</a>
```

To check all links on page for text and destination with the following request
##### POST
`https://crooned-service-202319074328.europe-west2.run.app/run-tests/`
##### Body
```json
{
  "URL": "https://sunshinevinyl.co",
  "scope": ["accessible-links"],
  "verbose": true
}
```

Without a parameter of `verbose: true` then the response will just state a `fail` if there is no text in any anchor tag, or the `href` is either empty or #.

With `verbose: true` then in the response will include a list of all anchor tags as above and `pass` for when there is a string in the tag and `href` has content, and `fail` for when either is missing. 

---
## Labels for Form Elements
Screen readers are the most common form of accessibility tooling. Without forms being correctly labelled, people using this assistive technology cannot properly navigate webpages.

**Example in HTML**
```html
<label for="email">Email Address:</label> 
<input type="email" id="email" name="email" required>
```

##### POST
`https://crooned-service-202319074328.europe-west2.run.app/run-tests/`
##### Body
```json
{
  "URL": "https://sunshinevinyl.co",
  "scope": ["labels-for-form-elements"],
  "verbose": true
}
```

Without a parameter of `verbose: true` then the response will be 

Without a parameter of `verbose: true` then the response will just state a `fail` if there is a missing label for a form or the `id` attribute is missing.

With `verbose: true` then in the response will include a list of all anchor tags as above and `pass` for when there is a string in the tag and `href` has content, and `fail` for when either is missing. 

```json
{
  result: {
	  item: https://example.com/img.png
	  result: fail
	  line: 367
  }
}
```




---
There are 4 categories of types of checks.

### Addition
Something doesn't exist, but it should 
	No verbosity
	No line needed
### Change
Something exists, but it is configured wrong
### Removal
Something exists and it shouldn't

>I checked this `website`, and the `results` are as follows. I checked it for this `scope`, and the `overall result` is that it is a `fail`. The `details` are for `item` 1, `something` at `line` 101 was a `result` of `pass` for this `reason`. 

```json
{
  "URL": "https://chuffed.solutions",
  "results": {
    "scope": "alt-text-for-images",
    "result": "fail",
    "reason": "some, or all, of the images are missing alt-text",
    "details": {
	    "item": {
		    "identified": "https://....image.png",
		    "line": 190,
		    "specific-result": "fail",
		    "specific-reason": "missing alt-text"
	    }
    }
  }
}
```