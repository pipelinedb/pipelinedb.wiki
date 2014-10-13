Welcome to PipelineDB! You are going to learn a lot over the next couple of weeks, and will be exposed to some of the most interesting concepts in computer science theory and software. But before we go down the rabbit hole it is important that you to understand the greater motivation and purpose behind what we're doing and what you are now a part of. Without further ado:

### Why are we doing this?

While the tech we are building is at the core of the company, the company itself is what we're really building. We believe that the fundamental purpose of work is to help ourselves live fulfilling lives. Much of that fulfillment can come from having stimulating and challenging work to immerse ourselves in, and much of it can come from the unique liberties, experiences, and rewards we may enjoy as a result of embarking on the risky adventure of building a company.

Our most ambitious goal is to build a thriving organization that demonstrably embodies this principle.

From a technology standpoint, we chose to build PipelineDB based on our previous experience with large-scale stream-processing infrastructure in the ad-tech industry. We discovered that there are many gaps in the relatively infantile stream-processing space, and we're building PipelineDB to fill some of the largest ones in order to create the most value.

And more generally, infrastructure to us is the most interesting type of software to create. Not only is it extremely challenging, but innovative infrastructure has the potential to give organizations completely new capabilities that we ourselves haven't even forseen. Just as innovation within other types of infrastructure such as telecom, transportation and shipping have transformed industries and improved our quality of life in countless ways, software infrastructure can be just as disruptive and meaningful. That's exciting to us.

### Why now? 

At some point, a certain volume and velocity of data reaches an inflection point at which it becomes prohibitively expensive to store everything statically before analyzing it in a reasonable amount of time. Processing data as it's produced can often be a dramatically cheaper alternative in terms of latency and hardware. As data volume and velocity have been steadily increasing across a variety of industries, a growing number of organizations are reaching this inflection point and are investing in stream-processing infrastructure as a result. Smaller companies without gigantic datasets are also beginning to favor stream-processing infrastructure as tools developed by and for larger organizations become more available.
![](http://www.pipelinedb.com/static/images/traction.png)

Indeed, we are at a unique point in the Information Age at which the default method of understanding digital information is transitioning away from the historically predominant batch and static model to a realtime and continuous model. The first phase of modern data technology innovation was fueled by companies realizing what they could do with enormous amounts of data, giving birth to technologies like Hadoop and companies such as HortonWorks and Cloudera. Now, organizations are realizing what they can do with data in real time, which has spawned the second phase of innovation in data that we are currently in.


While this trend has only recently begun to gain critical mass, it is not going to stop, making right now an opportune time to establish a strong foothold in one of the most promising sectors of technology.

### What unique value do we create?

Simplicity and accessibility are the main benefits PipelineDB will offer. Stream-processing systems such as the ones shown above generally expose their functionality through an application development framework. The framework model provides great flexibility because continuous computations can be implemented with arbitrary code. The downsides of this model are an increased complexity, steeper learning curve, and a commitment to a specific development framework. PipelineDB, in contrast, will expose all of its functionality through the ubiquitous SQL. No application code is required and all of the complexities of efficiently running continuous computations in real time are abstracted away.

Another major simplification to stream processing provided by PipelineDB is that it doesn't require an external datastore to store the results of continuous computations. Other stream processing frameworks generally don't manage long-term state, so an external system is required to augment the continuous processing layer. PipelineDB will take a different approach by seamlessly integrating computation with relational storage on the same hardware, so that continuous results are always available via regular SQL queries issued to the same system that's running continuous SQL queries.

### Let's dive in

Below you'll find selected readings that will give you a good primer for understanding and working with the PipelineDB architecture and code base.

#### Practical
* [[Following a SELECT Statement Through Postgres Internals||http://patshaughnessy.net/2014/10/13/following-a-select-statement-through-postgres-internals]] - A tour along Postgres' internal code path for a `SELECT` statement.
* [[Introduction to Hacking PostgreSQL|http://www.neilconway.org/talks/hacking/hack_slides.pdf]] - Practical guide to working in the PostgreSQL code base. Since PipelineDB is based off of Postgres, this is obviously useful.

* [[PostgreSQL style guide|http://www.postgresql.org/docs/current/static/source.html]] - PostgreSQL has a reasonable and pragmatic style guide, and we try to adhere to it as much as possible. 

#### Theory

* [[MillWheel: Fault-Tolerant Stream Processing at Internet Scale|http://www.cs.cmu.edu/~pavlo/courses/fall2013/static/papers/p734-akidau.pdf]] - Google's internal framework for stream processing applications. It's not SQL-based, but it is useful for understanding some of the common properties and challenges of stream-processing systems.

* [[Fault-tolerant and Scalable Joining of Continuous Data Streams|http://static.googleusercontent.com/media/research.google.com/en/us/pubs/archive/41318.pdf]] - Research by Google on the topic of joining streams of data. This is interesting to read because stream-stream joins are probably the most challenging area in stream processing. Joins on tables are hard, and stream-stream joins are effectively joins on infinitely large tables.

#### Earlier related technology

* [[Aurora|http://www.complexevents.com/wp-content/uploads/2006/01/cidr03.pdf]] - This research eventually led to [[StreamBase|http://en.wikipedia.org/wiki/StreamBase_Systems]]. StreamBase was acquired by TIBCO in 2013. They mostly catered to the financial trading industry, and as a result StreamBase is built for very high-throughput, low latency queries over small windows of time. 

* [[Continuous Analytics Over Discontinuous Streams|http://www.eecs.berkeley.edu/~franklin/Papers/sigmod10krishnamurthy.pdf]] - This is the research that eventually led to [[Truviso|http://en.wikipedia.org/wiki/Truviso]], which is the company whose technology was the most similar to PipelineDB. We've interviewed their founders extensively and are in contact with them still. The company was eventually acquired by Cisco after they suffered a number of business and operational issues. In terms of technology, the founders have said they regret a few things. First, they spent too much time on trying to make the system transparently handle out-of-order data. Secondly, they didn't have good scale-out support. Finally, their query engine took the union of all continuous queries and ran it as a single, massive equivalent query. This introduced way too much complexity and was only interesting in an academic sense.

