package com.mathias.spark

/**
  * Created by mitya on 15/07/2016.
  */

import java.time._
import java.time.format.DateTimeFormatter
import com.opencsv._
import java.io._
import scala.collection.JavaConverters._
import scala.util._

import scala.util.Try

object ScalaApp{


  def main(args: Array[String]): Unit = {

    def writeCsvFile(
                      fileName: String,
                      header: List[String],
                      rows: List[List[String]]
                    ): Try[Unit] =
      Try(new CSVWriter(new BufferedWriter(new FileWriter(fileName)))).flatMap((csvWriter: CSVWriter) =>
        Try{
          csvWriter.writeAll(
            (header +: rows).map(_.toArray).asJava
          )
          csvWriter.close()
        } match {
          case f @ Failure(_) =>
            // Always return the original failure.  In production code we might
            // define a new exception which wraps both exceptions in the case
            // they both fail, but that is omitted here.
            Try(csvWriter.close()).recoverWith{
              case _ => f
            }
          case success =>
            success
        }
      )

    val datetime_format = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss.SSS")

    val add = (listA: List[LocalDateTime], listB: List[LocalDateTime], hoursWindow: Int) => {
      //client B follows client A within X hours
      val followsCounts = listA.map(timeA =>
        listB.count(timeB => timeB.compareTo(timeA)>=0 & timeB.compareTo(timeA.plusHours(hoursWindow))<=0))
      val follows = followsCounts.count(_ >0)
      (follows, follows.toDouble/listA.size.toDouble)

    }

    val clientX = Tuple2("ID1", List(Tuple2("2015-05-09 10:04:25.375", "EXE"), Tuple2("2018-05-09 10:04:25.375", "EXE"), Tuple2("2019-05-09 10:04:25.375", "EXE")))
    val clientY = Tuple2("ID2", List(Tuple2("2015-05-09 10:06:25.375", "EXE"), Tuple2("2018-05-19 10:04:25.375", "EXE"), Tuple2("2019-05-09 10:07:25.375", "RFQ")))
    val clientZ = Tuple2("ID3", List(Tuple2("2015-05-09 10:04:25.375", "RFQ"), Tuple2("2018-05-09 10:04:25.375", "RFQ"), Tuple2("2019-05-09 10:04:25.375", "RFQ")))

    val clieantsAll = List(clientX, clientY, clientZ)
    val cross = clieantsAll.flatMap(x => clieantsAll.map(y => List(x, y)))


    val combss = cross.map(x => Tuple4(
      x(0)._1,
      x(1)._1,
      x(0)._2.map(e => Tuple2(LocalDateTime.parse(e._1, datetime_format), e._2)),
      x(1)._2.map(e => Tuple2(LocalDateTime.parse(e._1, datetime_format), e._2))
    ))



    val y = combss.par.map(x=> (x._1, x._2, add(x._3.map(_._1), x._4.map(_._1), 3), add(x._3.filter(_._2 =="EXE").map(_._1), x._4.map(_._1), 3))).toList
    val z = y.map(x => List(x._1, x._2, x._3._1.toString, x._3._2.toString, x._4._1.toString, x._4._2.toString))
    z.foreach(println)

    //writeCsvFile("/Users/mitya/Desktop/temp.csv", header= List("ID1", "ID2", "fllws", "fllwsRt"), rows = z)




  }
}
