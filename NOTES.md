## Summary of Changes

Fixed an issue in the Tasks API where status filtering was not working correctly. Updated the repository query to make sure filtering works properly.

## What I did not change

I didn’t touch the frontend because those were already working fine and not related to the issue.

## Biggest remaining risk

Right now there is no proper validation for query parameters, so in future it might lead to unexpected filtering behavior if invalid values are passed.

## Tools used

Used ChatGPT to understand Spring Boot repository query handling and to verify the correct filtering approach.
