## Spring Batch + Boot
> 
Spring Batch auto configuration is enabled by adding @EnableBatchProcessing (from Spring Batch) somewhere in your context.
By default it executes all Jobs in the application context on startup (see JobLauncherCommandLineRunner for details). You can narrow down to a specific job or jobs by specifying spring.batch.job.names (comma separated job name patterns).
If the application context includes a JobRegistry then the jobs in spring.batch.job.names are looked up in the registry instead of being autowired from the context. This is a common pattern with more complex systems where multiple jobs are defined in child contexts and registered centrally.
See BatchAutoConfiguration and @EnableBatchProcessing for more details.

## Spring Batch 3.0.0 (new feature)
* JSR-352 Support (http://docs.spring.io/spring-batch/trunk/reference/html/jsr-352.html )
* Upgrade to Support Spring 4 and Java 8
* Promote Spring Batch Integration to Spring Batch
* JobScope Support
* SQLite Support


## Scaling & Parallel
Many batch processing problems can be solved with single threaded, single process jobs, so it is always a good idea to properly check if that meets your needs before thinking about more complex implementations. Measure the performance of a realistic job and see if the simplest implementation meets your needs first: you can read and write a file of several hundred megabytes in well under a minute, even with standard hardware.
When you are ready to start implementing a job with some parallel processing, Spring Batch offers a range of options, which are described in this chapter, although some features are covered elsewhere. At a high level there are two modes of parallel processing: single process, multi-threaded; and multi-process. These break down into categories as well, as follows
* Multi-threaded Step (single process) 
* Parallel Steps (single process) 
* Remote Chunking of Step (multi process) 
* Partitioning a Step (single or multi process) 








