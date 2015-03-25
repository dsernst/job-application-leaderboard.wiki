We'll use MongoDB to store the data.

Each Job Search group will be stored as a Collection.

```
db.march15 = {
  {name: David Ernst, dailyApplications: [10, 9, 4, 30, 0, 10, 2, 4, 10, 0, 0, 6, 4], score: 89},
  {name: Neil Lokare, dailyApplications: [1, 2, 3, 4, 6, 9, 3, 10, 9, 6, 5, 5, 0, 0, 0], score: 63},
  {name: Kiran Rao, dailyApplications: [5, 10, 999, 4, 1], score: 1019}
}
```

The `score` field is a running sum so that we can diff each day to see how many new applications they did that day.

One way to grab the data would be to have a cronjob run at 5pm or so each day to parse out and insert the new data into the db.