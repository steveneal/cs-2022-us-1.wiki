      StructType schema = new StructType(new StructField[]{
                new StructField("TradeID", LongType, false, Metadata.empty()),
                new StructField("EntityID", LongType, false, Metadata.empty()),
                new StructField("MsgType", LongType, false, Metadata.empty()),
                new StructField("TradeReportID", LongType, false, Metadata.empty()),
                new StructField("PreviousReported", StringType, false, Metadata.empty()),
                new StructField("SecurityID", StringType, false, Metadata.empty()),
                new StructField("SecurityIdSource", LongType, false, Metadata.empty()),
                new StructField("LastQty", LongType, false, Metadata.empty()),
                new StructField("LastPx", DoubleType, false, Metadata.empty()),
                new StructField("TradeDate", DateType, false, Metadata.empty()),
                new StructField("TransactTime", TimestampType, false, Metadata.empty()),
                new StructField("NoSides", LongType, false, Metadata.empty()),
                new StructField("Side", LongType, false, Metadata.empty()),
                new StructField("OrderID", LongType, false, Metadata.empty()),
                new StructField("Currency", StringType, false, Metadata.empty()),
        });

        //TODO: load the trades dataset
        Dataset<Row> trades = session.read().schema(schema).json(path);

        //TODO: log a message indicating number of records loaded and the schema used
        log.info("Number of records load : " + trades.count() + ", Schema Used: " + schema);

        return trades;