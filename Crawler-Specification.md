When running a task in the queue:

1. Execute beforeCrawlUrl if defined on the crawl definition in a NodeJS sandbox, passing the task.
  1. Function can mutate the task, changing the url if desired.
2. Determine the rule to use from those defined on the crawl definition based on the task.url
3. If __beforeCrawlUrl is defined on the rule, execute it in a NodeJS sandbox, passing the task.
  1. If falsy is returned, stop and process the next url in the queue.
  2. If a string is returned, this url is used for navigation.
  3. If an object is returned, merge with the task object.
4. Sets userAgent/headers on the browser based on those specified on the crawl definition.
  1. If the rule defines userAgent/headers values use those instead.
5. Instruct the browser to navigate to the task url.
6. On finish loading, in the browser instance, execute __beforeScrape if defined on the rule.
7. Execute all functions defined on the rule object in the browser instance.
8. In the browser instance, execute __linkGatherer if defined and add the results to the queue.
9. In the browser instance, execute __afterScrape if defined on the rule, passing the result object.
  1. Result object can contain additional urls that will be added to the queue.
10. Return the browser to the pool.
11. If __afterCrawlUrl is defined on the rule, execute it in a NodeJS sandbox.
12. Execute afterCrawlUrl if defined on the crawl definition in a NodeJS sandbox, passing the task and result.
13. Store the result with metadata. (time start/time end/more timing/crawl url/optionally page screenshot)
