# Abhishek Wali

**Software engineer working on backend systems and developer tools**

I build full-stack apps and like the parts you have to trace to understand: how an API talks to its database, what happens when a request fails, and what makes a code review worth reading.

[Portfolio](https://abhishekh-wali-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/abhishek-wali-0628a524b) · [LeetCode](https://leetcode.com/u/Abhishek_wali/)

## CodeClarity

I'm building an AI-assisted code review tool that gives developers a change they can act on and a reason to make it.

**Example review · Fetch only the fields the endpoint returns**

```diff
- const users = await db.user.findMany();
+ const users = await db.user.findMany({
+   select: { id: true, name: true },
+ });
```

> This endpoint returns IDs and names. Select those fields in the query so the database sends back only what the response needs.

## Stack

**Languages** · Java, JavaScript, TypeScript, Python, SQL  
**Web** · React, HTML, CSS, Node.js, Express  
**Data and tooling** · PostgreSQL, MongoDB, Supabase, Docker, Linux, Git, GitHub Actions

I'm studying distributed systems and practicing data structures and algorithms in Java.

[GitHub contributions](https://github.com/Abhishekh3007#contribution-graph)

## Beyond code

I photograph places and scenes that make me stop for a second. [Stories Through Lenses](https://www.instagram.com/storiesthroughlenses_30/)
