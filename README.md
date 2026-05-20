Jason Nguyen

1. It makes most sense to put your automated tests in a Github actions that runs whenever code is pushed for the sake of consistency (so you don't forget) and convenience, otherwise it wouldn't exactly be automated.

2. No, a unit test would be better suited to check if a function is returning the correct output. End-to-end testing is better suited for testing higher level functionality.

3. Navigation analyzes the page right after it loads and shows a score for performance, accessibility, best practices, and SEO, as well as other performance metrics. Meanwhile, snapshot analyzes the current page and shows a score for just performance, accessibility, best practices, and SEO for smaller fractions.

4. The biggest issue with the app seems to be the initial loading time, so optimizing functions for loading elements/page layout could be improved. The site could also split up or cut down on the resources for each path to minimize the maximum path latency, which is currently a bit high. It also seems that the mobile viewport is unoptimized, currently delaying tap interactions by up to 300 ms.

[screenshot](tests_passed.png)