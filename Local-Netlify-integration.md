# WORK IN PROGRESS

# Motivation
We deploy our site with Netlify, and use Netlify 

# Setup
1. Install the Netlify CLI (https://docs.netlify.com/cli/get-started/#installation)
    `npm install netlify-cli -g`
2. Connect Netlify CLI to your Netlify account
    eg `netlify login`
3. Link the local project repo to the deployed Netlify repo
    `netlify link` -- I used the first option from four provided.

# Usage
Use the `netlify dev:exec ...` command, followed by the npm command you would normally run. 
    eg from `website/docs/experiment` run `netlify dev:exec npm start`



