When running a task in the queue:

1. Execute beforeCrawlUrl if defined on the crawl definition, passing the task. (sandbox)
2. Determine the rule to use based on the task.url
3. If __beforeCrawlUrl is defined on the rule, execute it in node land. (ideally in a sandbox)
    a. If false is returned, stop and process the next url in the queue.
4. Sets userAgent/headers on the browser based on those specified on the crawl definition.
    a. If the rule defines a userAgent/headers use those
    b. Otherwise, use the global userAgent/headers defined on the crawler.
5. Instruct the browser to navigate to the url
6. On finish loading, execute __beforeScrape if defined on the rule.
7. execute all functions defined on the rule object and store the result.
8. In the browser instance, execute __linkGatherer if defined and add the results to the queue.
9. In the browser instance, execute __afterScrape if defined on the rule.
10. Return the browser to the pool.
11. If __afterCrawlUrl is defined on the rule, execute it in node land. (ideally in a sandbox).
12. Execute afterCrawlUrl if defined on the crawl definition, passing the task, and result. (Sandbox)
