```
❯ mysqlslap --delimiter=";"   --create="CREATE TABLE a (b int);INSERT INTO a VALUES (23)"   --query="SELECT * FROM a" --concurrency=50 --iterations=200
```

<img src='https://user-images.githubusercontent.com/1851290/233968257-69ca6585-265e-4d61-bbe4-ae41a859a81d.png' width='800px' />
