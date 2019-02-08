# CS50 Lab 3
## Nitasha Kochar, CS50 Winter 2019
This README utilizes information provided in the CS50 crawler assignment. 

### crawler

The TSE *crawler* is a standalone program that crawls the web and retrieves webpages starting from a “seed” URL. It parses the seed webpage, extracts any embedded URLs, then retrieves each of those pages, recursively, but limiting its exploration to a given “depth”.

### Usage (User Interface)

The *crawler* module executes from the command line with usage syntax:
```c
./crawler seedURL pageDirectory maxDepth
```
where seedURL is used as the initial URL (must be an internal URL), where pageDirectory is the pathname for an existing directory in which to write downloaded webpages, and where maxDepth is a non-negative integer representing the maximum crawl depth (a maximal allowable value for maxDepth can be set in the code). The *crawler* module exports the following functions:

```c

/* The main method parses arguments and initializes the other modules. */
int main(int argc, char* argv[]);


/* Crawler takes in appropriate url, dataDir, and depth arguments and 
 * loops over pages to explore until the bag of webpages is exhausted. 
 * It returns 0 when the method is finished successfully, or it returns
 * a non-zero int if the method fails at any point. */
int crawler(char* url, char* dataDir, int depth);


/* Pagefetcher fetches a page from a URL. It utilizes webpage_fetch    
 * (defined in webpage.h). It returns true if the fetch was 
 * successful. Otherwise, it returns false.  */
bool pagefetcher(webpage_t* page);


/* Pagescanner extracts URLs from a page and processes one at a time. */
void pagescanner(webpage_t* webpage, bag_t* bag, hashtable_t* ht);

```

### Inputs and outputs

Input: the only inputs are command-line parameters; see the User Interface above.

Output: We save each explored webpage to a file, one file per page. We use a unique document ID as the file name, for document IDs 1, 2, 3, 4, and so forth. Within a file, we write

* the page URL on the first line,
* the depth of the page (where the seed is depth 0) on the second line,
* the page contents, beginning on the third line.


### Assumptions

No assumptions beyond those that are clear from the spec.

Since the crawler pulls pages out of a bag data structure, we cannot expect any particular crawl order. As long as we explore everything within the maxDepth neighborhood, the crawler has done its job. 

The crawler completes and exits when it has nothing left in its bag - no more pages to be crawled. The maxDepth parameter indirectly determines the number of pages that the crawler will retrieve.


### Compilation

To compile, simply `make`.

To test, simply `make test`.
See [TESTING](TESTING.md) for details of testing and an example test run.

Try testing with `MEMTEST` by editing Makefile to turn on that flag and then `make test`.