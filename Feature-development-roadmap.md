*Key:*<br />
⭕️ Not yet started<br />
🟡 In progress<br />
✅ Done<br />

# Instructions and documentation

⭕️ Installing a fresh WordPress for nest

⭕️ Signing up for Twitter developer account if you want automated backups

⭕️ Installing necessary WordPress plugins

⭕️ Installing and modding theme

⭕️ How to run script to convert archive to CSV

⭕️ How to import archive to WordPress

🟡 Nest workflow

- Tweets created from WordPress will not be published to Twitter (would create archive loop), but publishing to Twitter will save back to WordPress

```mermaid
flowchart TD
    WordPress -- tweet from dashboard --> Twitter;
    Twitter -- archiver --> WordPress;
    WordPress -- tweet as new post --> WordPress;
```

# glitch.me browser app for tweetsJS-to-tweetsCSV.pl

⭕️ Create interface on glitch.me so you can convert files without using the command line

- May need to include file chunking if browser hangs on large archives
- Verify no data is stored on glitch's servers

# Mod of <a href="https://github.com/ozh/ozh-tweet-archiver">ozh/ozh-tweet-archiver</a>

⭕️ Creat default Tweet post type

- Allows you to use Post type for posts and distinguish them from Tweets, which may have special behavior with code snippets 

⭕️ Add ability to auto-import multimedia

- Plugin currently hotlinks to Twitter
- Need a way to make a local backup
- Ideally include some mechanism to define import size limits and specify which types are downloaded (e.g. exclude video)

⭕️ Attach multimedia to tweets as custom field

- Allow up to four per post as custom fields, preserving order
- Render as photo sets according to Twitter behavior
- Ideally combine with import multimedia for native UI

⭕️ Add flag when tweet data has been edited on WordPress and varies from import

- See Mastodon implementation suggestion: https://github.com/mastodon/mastodon/issues/981#issuecomment-493412480
- Adding "edited on" and timestamp likely sufficient
- Prefer integrating a diffchecker plugin to make changes readable

⭕️ Create threads hierarchical taxonomy

- Add tweets to a thread by putting them in the same thread category
- Organize threads with topics non-hierarchical taxonomy (tags specific to threads, separate from tags on individual tweets)
- Set thread taxonomy to display with oldest tweet first
- Create an archive page showing all threads by topic (use native interface for adding descriptions/summaries)

⭕️ Create mentions non-hierarchical taxonomy

- Keeps mentions separate from hashtags
- Link mentions to users to associate tweets with contact management system
- Call mentions of user when viewing user’s page along with contact book entry
- Backend to include contact management system, but frontend to only display conversations

# Mod of <a href="https://github.com/ozh/ozh-tweet-archiver-theme">ozh/ozh-tweet-archiver-theme</a>

✅ Rewrite using semantic tags instead of `<div>`s

✅ Add Twitter references and tools sidebar

✅ Rewrite for proper responsiveness (completed 11/20/2022)

✅ Add web intents to allow likes & retweets from nest

✅ Add WordPress customizer GUI support with editable widgets (completed 11/20/2022)

✅ Include page of links to Twitter settings (*demo:* https://s.qiouyi.lu/tweets/settings)

# Mod of wordpress-dashboard-twitter

Not on Github: https://wordpress.org/plugins/wordpress-dashboard-twitter/

⭕️ Add support for 280-character tweets

⭕️ Add web intents to support liking tweets from dashboard

⭕️ Add support for conversational context & threads

⭕️ Add infinite scroll or at least increase number of tweets visible on load

# Twitter contact management tool

⭕️ Import list of Twitter users as WordPress users

⭕️ Annotate how to use native WordPress user management tools to annotate users and add contact information