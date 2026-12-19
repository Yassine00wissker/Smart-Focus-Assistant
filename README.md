# Smart-Focus-Assistant
Objective: Develop a real-time desktop application that analyzes webcam footage to identify visual indicators of distraction during study sessions.

## Functional requirements
| ID | Feature | Priority |
| :--- | :--- | :--- |
| FR01 | Real-time webcam capture | Essential |
| FR02 | Face detection and tracking | Essential |
| FR03 | Eye closure detection | Essential |
| FR04 | Head pose estimation | Essential |
| FR05 | Looking-away detection | Essential |
| FR06 | Mobile phone detection | Essential |
| FR07 | Focus score calculation | Essential |
| FR08 | Audio and visual alerts | Essential |
| FR09 | Study session history | Advanced |
| FR10 | Analytics dashboard | Advanced |

## What makes our version advanced?
We will implement more than the basic detection features.
- Modular architecture: every detection algorithm has its own module.
- Real-time processing: monitor FPS and inference latency.
- Configuration management: adjustable detection thresholds.
- Event management: record distraction events.
- Testing: unit tests and integration tests.
- Performance optimization: avoid unnecessary model inference.
- Analytics: calculate focus trends and session statistics.
