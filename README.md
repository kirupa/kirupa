# Hi, I'm Kirupa!

I make tutorials, interactive examples, and tools for people who like learning how things work. You can find my articles and demos at [kirupa.com](https://www.kirupa.com), and join the conversation on the [kirupa forum](https://forum.kirupa.com).

This repository is the public playground for many of those tutorials. It has standalone HTML, CSS, and JavaScript examples, data structures and algorithms, React projects, animation experiments, reusable utilities, and a native iOS webview sample.

## What's new

The latest tutorial examples explore how a character moves through a grid, avoids obstacles, and finds a path to a destination:

- [Grid movement with obstacles](examples/grid_movement_obstacles.htm) introduces movement around blocked cells.
- Breadth-first search (BFS) finds the shortest path on an unweighted grid. There is a [starter example](examples/grid_movement_pathfinding_start.htm) and a [completed example](examples/grid_movement_pathfinding.htm).
- Dijkstra's algorithm handles weighted grid navigation. It also has a [starter example](examples/grid_movement_dijkstra_start.htm) and a [completed example](examples/grid_movement_dijkstra.htm).

The October updates added these examples and refreshed their grid styling and artwork. The Dijkstra examples now include hamburgers and a rocket destination, along with improvements to the end-of-walk status display. The [stack example](data_structures_algorithms/stacks.htm) also received a correction to its last-item console output.

## Projects I'm working on

| Project | What it does and what's changed |
| --- | --- |
| [Humanish](https://github.com/kirupa/humanish) | A Markdown-based writing app for macOS, iPhone and iPad, and the browser. The editor was recently renamed to Humanish, and the [web version](https://www.kirupa.com/humanish/) moved to kirupa.com/humanish. Recent work improves the AI critique and revision loop, comment navigation, window sizing, and Markdown editing behavior. The iOS build is newer and still has some feature gaps. |
| [KONVO](https://github.com/kirupa/KONVO) | An agent skill for writing and revising technical explanations while keeping the author's voice and judgment. Recent updates add structured critiques, conversational editorial review, learning from the author's revisions, and correctness checks. The latest guidance uses patterns measured in my pre-AI tutorials to make the writing clearer and more natural. |
| [Forum Yappers](https://github.com/kirupa/forum-yappers) | An AI-assisted Discourse experiment with persona-based bots, webhook replies, and scheduled topics, quizzes, coding challenges, and archive spotlights. Recent changes add a durable challenge leaderboard, improve formatting and links, and update model routing. When a model is unavailable, the bots stay quiet instead of posting canned content. |
| [Architecture portfolio](https://github.com/kirupa/architecture) | A static portfolio demo with large project photography and category navigation. The latest changes add horizontal and hamburger-menu route variants. |
| [Emoji Gazette](https://github.com/kirupa/emoji-gazette) | A static emoji browser with a generated Unicode dataset and category filtering. Recent work updates the visual style, card spacing, and compact flyout navigation. |

I also keep [MCP server](https://github.com/kirupa/awesome-mcp-servers) and [remote MCP server](https://github.com/kirupa/awesome-remote-mcp-servers) collections here for reference.

## Where kirupa.com lives

The entirety of [kirupa.com](https://www.kirupa.com) is stored and managed in **kirupaWWW**, my private repository. It is the home for the full website; this public repository contains tutorial examples and supporting code. This repo is also where the most action happens, both in terms of commit activity as well as harebrained experiments.

Because kirupaWWW is private, its contents aren't publicly accessible. The published tutorials and examples are available on kirupa.com.

## Explore the tutorial code

- [Examples](examples/) for standalone browser demos and experiments.
- [Data structures and algorithms](data_structures_algorithms/) for walkthroughs and visualizations.
- [Animations](animations/) and [Creating Web Animations](creating_web_animations/) for motion examples.
- [Canvas](canvas/), [math](math/), and [UI](ui/) experiments.
- [JavaScript](js/) and [tools](tools/) for shared utilities, including easing equations and random colors.
- [React](reactjs/) examples and a [Swift WKWebView sample](webview-ios-test/) for hosting web content in a native iOS app.

For the explanations that go with the code, start at [kirupa.com](https://www.kirupa.com).
