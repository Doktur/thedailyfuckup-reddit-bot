# thedailyfuckup-reddit-bot

### Description
This is an automated content distribution bot for [thedailyfuckup.com](https://thedailyfuckup.com). Its primary purpose is to share daily updates and articles from the website to relevant subreddits to keep the community informed.

### Purpose & Functionality
- **Content Sharing:** Automatically pulls new articles from the source website via RSS/API.
- **Native Integration:** Formats and submits posts to Reddit using the PRAW (Python Reddit API Wrapper) library.
- **Scheduled Updates:** Operates on a daily schedule to ensure timely delivery of content.

### Compliance & Ethics
- **Rate Limiting:** The bot is configured to respect Reddit’s API rate limits and will include a specific User-Agent string.
- **Transparency:** All posts will be clearly identified as being posted by an automated tool.
- **Subreddit Rules:** The bot will only post to subreddits where it has been granted permission or where the content aligns strictly with community guidelines.

### Status
Currently in **Active Development**.
