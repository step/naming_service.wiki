# Naming Service 



## Search

### URL Formats

- /search?q=some
- /search?q=some&batch=3
- /serach?q=some&batch=2&gender=M
- /search?batch=3

### Assumptions

- Query should be case insensitive
- Query should match part of the value
   Ex: /search?q=say   should give results having Sayli, Sayali, etc.,
- Handle errors softly
- Output Format
	
	```
	{
		number_of_results: 2,
		results: [
			{Intern}, {Intern}
		],
		error: null
	} 
	```
- Error object 
	```
	{
		code: 123,
		message: "Some Message goes here"
	}
	```


### Questions

- Only Specific fields as output
	Ex: Need only github usernames of all batch 4 interns
- Error codes & Error Messages
  - No Parameters in the url
  - Given filters does not exists in the system
       Ex: /serach?gen=M     instead of     /search?gender=M


