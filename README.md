# YouTube Trend Catcher

## Business Problem
This workflow addresses the challenge of generating high-quality YouTube video ideas by analyzing trending content within a specific niche. It helps creators identify what resonates with their audience and leverage community feedback to enhance content strategy.

## How it Works
1. **Schedule Trigger**: Initiates the workflow at 6 AM daily to gather fresh data.
2. **YouTube Nodes**: Fetches videos from selected channels based on their performance over the last week. The workflow queries videos from multiple influencers in the niche.
3. **Merge Node**: Combines the data from all the fetched videos for further processing.
4. **Split in Batches**: This node allows for handling multiple video items efficiently.
5. **Edit Fields**: Prepares the data by extracting relevant fields such as video title and ID.
6. **HTTP Request**: Retrieves comments for each video to analyze viewer feedback.
7. **Get Video Data**: Gathers additional details about the videos, such as content duration and statistics.
8. **If Node**: Filters videos based on their duration, allowing only those longer than 3 minutes and 30 seconds to proceed.
9. **Code in JavaScript**: Extracts and cleans comments, focusing on top user feedback to identify actionable insights.
10. **Edit Fields1**: Prepares the cleaned data for the next steps.
11. **Basic LLM Chain**: Utilizes a language model to generate creative video concepts based on the gathered data and identified signals.
12. **Structured Output Parser**: Formats the output into a structured list of video concepts.
13. **Split Out**: Distributes the generated concepts for further processing.
14. **Append Row in Sheet**: Logs the final video ideas into a Google Sheet for tracking and future reference.

## Prerequisites
- **n8n**: Install n8n to run the workflow.
- **YouTube API Key**: Obtain an API key for YouTube Data API.
- **Google Sheets API**: Set up Google Sheets API for logging video concepts.
- **OAuth2 Credentials**: Configure OAuth2 for accessing YouTube and Google Sheets.

## Setup
1. Clone the repository to your local machine.
2. Install n8n and set up the environment.
3. Obtain and configure your YouTube and Google Sheets API credentials.
4. Import the workflow JSON into n8n.
5. Update the API keys in the workflow where necessary.
6. Test the workflow by triggering it manually to ensure everything is functioning as expected.
7. Schedule the workflow to run automatically at your desired time.