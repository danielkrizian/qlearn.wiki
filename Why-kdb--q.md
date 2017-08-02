## 3 in 1 language: CRUD, analytics and general programming

A typical database installation requires three teams: the database administrator, the schema designer, and the end user. With kdb +, all **three teams can be combined into one**. An analyst obtains data, records it into a kdb + database, and later analyzes the data themselves. This is all possible because kdb +, though in name is a database, is merely a combination of the file system and the q programming language. Backups, permissions and segments are all delegated to the file system. Creating, deleting, and modifying tables are all features of the q programming language or the file system. Q allows data to start as small in-memory tables. If the tables grow or are expected to grow, they can be moved to disk. And finally, if the tables grow beyond the size of either the local file system, or the amount of data typically held simultaneously in memory, they can be segmented across multiple directories and/ or file systems. None of these features requires a database administrator. Of course if the project is successful, these three roles may be split among teams, but that is an option and not a necessity.

A common data analysis work-flow consists of connecting to a database, performing a query to extract the desired dataset, and then analyzing the records. It is often the case that different scripting languages are used to extract data from the database and perform the analysis. Python and Perl, for example, are often used to extract data and R and Matlab are used for the data analysis. While nothing prevents a kdb + database from being used as the back-end database in this example, it is also possible to use q as the scripting language for data retrieval and analysis. This enables seamless integration of data and analytics. Alternatively, because both the scripting language and the database are both running q programs, a q function defined in a script can be sent to the database where it is evaluated and then only the results are returned. This is a **reversal of the paradigm where data is brought to the analytics**. With q, analytics can be sent to the data.

The advantages of using the same scripting language to both build and query the database, go beyond using the high level algorithms provided by q for data manipulation. The synergies work both ways. You can also use tables and high level database operators in your own analytics. In addition to the standard primary data structures such as lists and maps, kdb + also has tables.

## Speed

[Performance benchmark on 1.1bn records data](http://tech.marksblogg.com/benchmarks.html)

By far the biggest selling point for kdb + is its speed. Kdb + is a column oriented database, which means that, unlike most databases where rows of data are stored together, data in kdb + is stored by column. Each **column is stored in contiguous memory**, both in-process and on-disk, allowing computations across columns to be performed with astonishing speed. When the results of a vector operation are then used as the inputs of the next operation, all the data stored in the **CPU's memory cache** can be accessed immediately without needing to search in the slower/ larger caches or even the slowest and largest memory store located on the motherboard. 

In addition, modern CPUs provide custom interfaces to accelerate **vector processing**. Kdb + takes full advantage of these optimizations to achieve optimal performance. Saving data in columns instead of rows also allows each column to be **mapped in and out of memory** when needed, thus reducing the need for all data to be loaded simultaneously. All updates in kdb + are performed in a single thread. This **removes the need for any resource locking**, and thus provides another speed enhancement.

## Expressiveness

Derivatives pricing library doing powerful stuff in just one page of source code. _To be included._

## kdb+/q developers attract premium salaries
_Data to be included._

## Philosophy
- array (or vector) oriented
- functional
- CEP 