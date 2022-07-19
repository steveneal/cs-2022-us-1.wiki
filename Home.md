<div class="aju" style="cursor: default; float: none; padding: 0px 16px; align-items: center; display: flex; height: 80px; min-width: 40px;"><div class="aCi" style="position: relative;"><img id=":mc_3-e" name=":mc" src="https://ssl.gstatic.com/ui/v1/icons/mail/profile_mask_2x.png" class="ajn" jid="cynthiashiyue@gmail.com" data-hovercard-id="cynthiashiyue@gmail.com" data-name="Zhou Shiyue" aria-hidden="true" style="display: block; width: 40px; height: 40px; border-radius: 50%; background-color: rgb(204, 204, 204);"></div></div><div class="gs" style="margin: 0px; padding: 0px 0px 20px; width: 1024px;"><div class="gE iv gt" style="font-size: 0.875rem; padding: 20px 0px 0px; cursor: auto;">

Zhou Shiyue <cynthiashiyue@gmail.com> | Zhou Shiyue <cynthiashiyue@gmail.com> | 1:56 PM (0 minutes ago) |   |  
-- | -- | -- | -- | --
Zhou Shiyue <cynthiashiyue@gmail.com>
to me | to me
to me

</div><div id=":vh"><div class="qQVYZb"></div><div class="utdU2e"></div><div class="lQs8Hd" jsaction="SN3rtf:rcuQ6b" jscontroller="i3Ohde"></div><div class="btm"></div></div><div class=""><div class="aHl" style="margin-left: -38px;"></div><div id=":vu" tabindex="-1"></div><div id=":vj" class="ii gt" jslog="20277; u014N:xr6bB; 4:W251bGwsbnVsbCxbXV0." style="direction: ltr; margin: 8px 0px 0px; padding: 0px; position: relative; font-size: 0.875rem;"><div id=":vi" class="a3s aiL " style="font: small / 1.5 Arial, Helvetica, sans-serif; overflow: hidden;"><div dir="ltr"> StructType schema = new StructType(new StructField[]{<br>                DataTypes.createStructField("<wbr>TraderId", LongType,false),<br>                DataTypes.createStructField("<wbr>EntityId", LongType,false),<br>                DataTypes.createStructField("<wbr>MsgType", LongType,false),<br>                DataTypes.createStructField("<wbr>TradeReportId", LongType,false),<br>                DataTypes.createStructField("<wbr>PreviouslyReported", StringType,false),<br>                DataTypes.createStructField("<wbr>SecurityID", StringType,false),<br>                DataTypes.createStructField("<wbr>SecurityIdSource", LongType,false),<br>                DataTypes.createStructField("<wbr>LastQty", LongType,false),<br>                DataTypes.createStructField("<wbr>LastPx", DoubleType,false),<br>                DataTypes.createStructField("<wbr>TradeDate", DateType,false),<br>                DataTypes.createStructField("<wbr>TransactTime", StringType,false),<br>                DataTypes.createStructField("<wbr>NoSides", IntegerType,false),<br>                DataTypes.createStructField("<wbr>Side", IntegerType,false),<br>                DataTypes.createStructField("<wbr>OrderID", LongType,false),<br>                DataTypes.createStructField("<wbr>Currency", StringType,false)<br>        });<br><br><br>        //TODO: load the trades dataset<br>        Dataset&lt;Row&gt; trades =  session.read()<br>                .schema(schema)<br>                .json(path);<br><br><br>        //TODO: log a message indicating number of records loaded and the schema used<br>       <span> </span><a href="http://log.info/" target="_blank" data-saferedirecturl="https://www.google.com/url?q=http://log.info&amp;source=gmail&amp;ust=1658339800004000&amp;usg=AOvVaw0TUoniwTQq_mNHBq_vC46I" style="color: rgb(17, 85, 204);">log.info</a>("loaded number: "+ trades.count()+ "; schema used: "+ schema);<br>        return trades;<br>    }<br><br>}<div class="yj6qo"></div><div class="adL"><br style="color: rgb(34, 34, 34); font-family: Arial, Helvetica, sans-serif; font-size: small; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Zhou Shiyue <cynthiashiyue@gmail.com>
1:56 PM (0 minutes ago)
to me

 StructType schema = new StructType(new StructField[]{
                DataTypes.createStructField("TraderId", LongType,false),
                DataTypes.createStructField("EntityId", LongType,false),
                DataTypes.createStructField("MsgType", LongType,false),
                DataTypes.createStructField("TradeReportId", LongType,false),
                DataTypes.createStructField("PreviouslyReported", StringType,false),
                DataTypes.createStructField("SecurityID", StringType,false),
                DataTypes.createStructField("SecurityIdSource", LongType,false),
                DataTypes.createStructField("LastQty", LongType,false),
                DataTypes.createStructField("LastPx", DoubleType,false),
                DataTypes.createStructField("TradeDate", DateType,false),
                DataTypes.createStructField("TransactTime", StringType,false),
                DataTypes.createStructField("NoSides", IntegerType,false),
                DataTypes.createStructField("Side", IntegerType,false),
                DataTypes.createStructField("OrderID", LongType,false),
                DataTypes.createStructField("Currency", StringType,false)
        });


        //TODO: load the trades dataset
        Dataset<Row> trades =  session.read()
                .schema(schema)
                .json(path);


        //TODO: log a message indicating number of records loaded and the schema used
        [log.info](http://log.info/)("loaded number: "+ trades.count()+ "; schema used: "+ schema);
        return trades;
    }

}