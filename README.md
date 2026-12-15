![Discussion Forum: The front page with the pinned welcome topic, the most recently active topics, the category list and the Latest, Top this month and Unanswered tabs.](.github/discussion-forum.png)

# Discussion Forum

An open source discussion forum for a community of hobbyists, with topics in categories, replies with photos, marked solutions and a daily email digest. Use the discussion forum as it is, or ask an AI agent such as Claude Code for each change your community needs.

**[Run the discussion forum on your machine](https://elements.dev/apps/discussion-forum)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Categories.** Topics belong to a category such as Projects, Tools, Finishing or Help. Each category has its own page with the latest, top and unanswered topics.
- **Topics and replies.** A member starts a topic and others reply. A reply can quote an earlier post, and posts are written in markdown.
- **Photos.** A member uploads photos in a post, and the editor adds each photo to the post as markdown.
- **Likes and solutions.** Members like posts. In the Help category the person who asked, or a moderator, marks the reply that solved the problem, and the topic shows a Solved banner.
- **Daily digest.** Each morning at 8am a member receives one email listing the new replies in the topics the member follows. A member follows a topic by starting it or replying to it.
- **Moderation.** A moderator pins a topic, locks it, moves it to another category and hides a post.

## Elements

You continue building the discussion forum with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This discussion forum is built with these parts of Elements:

- **Live tables.** Topic lists, posts and likes update on every open copy of a page when a member posts, replies or likes.
- **Sign-in and sessions.** Member and moderator accounts. A signed-in member can post, and only a moderator can pin, lock or move a topic.
- **Jobs and cron.** A cron line runs a job at 8am that queues one digest email job for each member with new replies.
- **Email.** The daily digest email lists the new replies in the topics a member follows.
- **RPC functions.** The browser calls server functions directly, such as the functions that follow a topic or pin it.
- **File uploads.** Members upload photos for posts and an avatar for the profile.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
