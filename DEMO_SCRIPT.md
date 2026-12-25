# Demo script: Customer Churn Preparation

Video: [DEMO_VIDEO.mp4](./DEMO_VIDEO.mp4) (48 s, Walkthrough)

| Time | On screen | Narration |
|---|---|---|
| 0:00-0:10 | Title card | Why do customers leave a bank? Before any model can answer that, the data must be clean. That is the work in this Lloyds job simulation. |
| 0:10-0:19 | Architecture diagram | Three sheets are joined by customer number. Missing values and extreme values are checked, and the columns are prepared for a model. |
| 0:19-0:27 | What was prepared | The merged table has more than five thousand rows and twenty four columns, with no missing values. |
| 0:27-0:38 | One important assumption | One thing to know. The real churn column did not match, so the report used the support ticket status instead. That must be fixed before training a model. |
| 0:38-0:47 | How to run and status | The folder holds the finished report. The code and the data are not included, so nothing was run for this video. |

<!-- detailed-video:start -->
## Detailed video

Video: [DEMO_VIDEO_DETAILED.mp4](./DEMO_VIDEO_DETAILED.mp4) (2:54, 1080p)

| Time | On screen | Narration |
|---|---|---|
| 0:00 | The most important column did not fit | It said which customers had really left. So this practice report used another column, which answers a very different question. |
| 0:08 | Who will leave the bank? | Finding a new customer costs more than keeping one. So a bank wants to know who may leave. |
| 0:14 | Who will leave the bank? | This is the first step: prepare the data. Only the report is here, so I check the report itself. |
| 0:21 | What it can do | These are the main features. Three data sheets joined. Missing values and outliers checked. |
| 0:29 | What it can do | Also: charts of age and spending. Features ready for a model. |
| 0:34 | Architecture | The data comes from three sheets: people, payments, and calls to the service. |
| 0:40 | Architecture | They are joined by the number of the customer. Then missing values and extreme values are checked. |
| 0:46 | Architecture | At the end, all columns are ready for a model. |
| 0:50 | One run, step by step | Here is one run, step by step. Load three sheets. Join by CustomerID. |
| 0:57 | One run, step by step | Then: check missing values and outliers. Scale and encode. |
| 1:03 | Joining the sheets | Here is the most important sentence. The sheet that says who really left did not fit. |
| 1:09 | Joining the sheets | So the report uses another column: was the problem of the customer solved, or not? But that is a different question. A happy customer can have an open problem, and an unhappy one can leave without a call. |
| 1:22 | Two groups | With this column, almost half of the customers count as lost. For a real bank, that would be a disaster. So it is not a good replacement. |
| 1:32 | Is there a pattern? | On the left is the age. Both boxes are almost the same. |
| 1:36 | Is there a pattern? | On the right is the money. Both rows cover the same range. |
| 1:41 | What the report says | But the report says that the groups have different ages, and different spending. Its own charts do not show that. |
| 1:49 | No connection | This picture confirms it. Every number between two columns is close to zero. A model could not learn much from them. |
| 1:57 | The cleaning | The cleaning is good work. Extreme values are limited, and not deleted, so no customer is lost. |
| 2:04 | The cleaning | But the data is scaled before it is split. That can give the model a small look at the test. |
| 2:11 | Design choices | Why is it built this way? Outliers are capped, not deleted, so no customer is lost. |
| 2:18 | What a reviewer should know | One customer can have many payments and many calls. Joining them multiplies the rows. There are over five thousand rows, but customer numbers only up to one thousand. |
| 2:28 | What a reviewer should know | The code and the data are not in this folder. So I could not repeat anything. |
| 2:34 | What a reviewer should know | And please say clearly that this was a simulation, and not a job at the bank. |
| 2:39 | Run it yourself | To run it yourself, there is one command. You find it in the README. |
| 2:45 | Run it yourself | Its status today: report only, static walkthrough. |
| 2:49 | Closing card | Next: use the real column, with one row for each customer. |

<!-- detailed-video:end -->
