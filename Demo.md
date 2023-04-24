```
❯ mysqlslap --delimiter=";" --create="CREATE TABLE a (b int);INSERT INTO a VALUES (23)" --query="SELECT * FROM a" --concurrency=50 --iterations=200
```

<img src='https://user-images.githubusercontent.com/1851290/233968257-69ca6585-265e-4d61-bbe4-ae41a859a81d.png' width='800px' />

```
❯ mysqlslap --concurrency=5 --iterations=20 --number-int-cols=2 --number-char-cols=3 --auto-generate-sql
```

<img src='https://user-images.githubusercontent.com/1851290/233970598-443aba56-5b1b-480b-a6e0-3f43afb56bc4.png' width='800px' />
