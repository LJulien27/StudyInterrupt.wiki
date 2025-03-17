# February 3rd:

# February 27th (Scribe: Olivier):
TA Instructions:
- use jira to work in agile format
- write documentation relative to the work (or more documentation)

TA Suggestions/Advice:
- Aim for about 200 tokens for llm
- LLMs: gcp or dragon
- Mind the importance of finding the right prompt (find the correct format for the queries)
- Tables are hard to deal with. Be mindful of formulas and special characters
- Don’t store files directly in database (sql/mongodb) cuz its stored in binary. Instead, store a link to the file in the database
- Consider a whiting out program (ex: delete files after 24 hours/stash them temporarily)
- Manage user flow and limit the user control. Manage the impact and cost for the llm. Start strict, then slowly give freedom

File Storage:
- File storing takes time, how will we manage large files?
- Blob upload, file upload, blob bucket (google drive? mongodb, not an option)? Storing files in cookies?
- Whiting out program (delete files after 24 hours/stash them temporarily)
storing files in cookies?
- For LLMs, each chat gets a thread that has expiry date, you can choose to store it longer (retrieving the sent files however is a pain)
- Without needing to retrieve the file after, we wouldn’t need to cache the file and could stick with the thread to the llm alone
- Set maximum parameters (file size and format)
