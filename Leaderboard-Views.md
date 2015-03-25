These will be the views you can sort the leaderboard by:

### Total
can use `document.score`

### Last 30 Days
can use `document.dailyApplications.slice(-30).reduce(function sum(memo, value) {return memo + value;})`

### Last 7 Days
can use `document.dailyApplications.slice(-7).reduce(function sum(memo, value) {return memo + value;})`

### Previous Day
can use `document.dailyApplications.slice(-1).reduce(function sum(memo, value) {return memo + value;})`