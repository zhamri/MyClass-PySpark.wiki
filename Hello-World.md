```
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName("pyspark-basic").getOrCreate()

spark.version

df = spark.read.csv("gs://mymohes-bucket/public_use-industry-employment-growth.csv")
df.show()

df = spark.read.csv("gs://mymohes-bucket/public_use-industry-employment-growth.csv", header = True)
df.show(5)

df.show(10, truncate = False)

df.printSchema()

df.describe()

df.select(["column1","column2","column3","column4","column5"]).show(10)

df_test1 = df.select(["column1","column2","column3","column4","column5"])
df_test1.show(10, False)

df_test1.filter(df_test1.column4=="B").show(20,False)

df_test1.where(df_test1.column4=="C").show(20,False)
```