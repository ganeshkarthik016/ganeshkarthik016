# Hey, I'm Ganesh Karthik 👋

CS undergrad @ IIITDM Jabalpur. I build backends and the apps on top of them, and I do competitive programming.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/ganeshkarthikb)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:ganeshkarthik2007.gk@gmail.com)

## Projects

### 📚 [BookHub](https://github.com/ganeshkarthik016/bookHub) · [Live demo](https://book-hub-ashy-six.vercel.app)

A notes-sharing platform for students, with playlists, comments and live notifications.

- Built-in **MCP server**: students connect their own AI app to search their notes and get quizzed with page numbers
- Uploaded PDFs go through a background queue that extracts the text, so what's inside them is searchable
- Tested and deployed through GitHub Actions

`Node.js` `Express` `MongoDB` `Redis` `BullMQ` `Socket.IO` `React`

### 🧣 [Blanket Run](https://github.com/ganeshkarthik016/blanket_run) · [Live demo](https://blanket-run-wemvcu.amplify.app/#/)

Gets donated blankets from collection points to night shelters through local volunteers. Built by a team of four for AWS Winter Hacks 2026.

- Every stock change is a single DynamoDB transaction, so two volunteers can't claim the same blanket
- Race-tested with 20 simultaneous claims on 30 blankets: 6 win, 14 are turned away, 0 oversold

`AWS Lambda` `DynamoDB` `API Gateway` `Cognito` `Express` `React`

### 🔗 [Meshlink](https://github.com/ganeshkarthik016/meshlink-v1)

Terminal chat and file sharing over a local network, with no central server.

- Finds peers over UDP and forwards messages from peer to peer across the mesh
- Chat is encrypted with ChaCha20-Poly1305, and downloads are verified with SHA-256

`Python` `TCP/UDP sockets`

### ⏰ [CP Reminder 2.0](https://github.com/ganeshkarthik016/CPReminder2.0)

An Android app that rings 30 minutes before every Codeforces contest, and at 10:30 PM if you haven't submitted anything that day. [Featured on GENZ TECH](https://genztech.blog/p/cp-reminder-iiit-jabalpur-codeforces-streak/).

`Kotlin` `Jetpack Compose` `WorkManager`

## Stack

| | |
| --- | --- |
| **Languages** | C++, JavaScript, Python, Kotlin, Java |
| **Backend** | Node.js, Express, Socket.IO, BullMQ |
| **Data** | MongoDB, Redis, DynamoDB, MySQL |
| **Frontend & mobile** | React, Tailwind CSS, Jetpack Compose |
| **Cloud & tools** | AWS, Docker, GitHub Actions, Git |
