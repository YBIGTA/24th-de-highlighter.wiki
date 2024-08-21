<div align="center">
<img width="1364" alt="logo" src="https://github.com/user-attachments/assets/13f94979-4260-4f2d-91d7-21de485d55ff" />
</div>

![image](https://raw.githubusercontent.com/YBIGTA/24th-de-highlighter/ec01923f135d5b927a3a0d43e73fe16f5f06eefe/assets/overview.svg)

## 목차
- [Architecture](#architecture)
- [Kafka Producer](#kafka-producer)
  - [Video Stream](#video-stream)
  - [Live Chatting API](#live-chatting-api)
- [Kafka Streams](#Kafka-Streams)
- [Kafka Broker](#kafka-broker)
- [Kafka Consumer](#kafka-consumer)
  - [Spark](#spark)
  - [Data Preprocessor](#data-preprocessor)
- [InfluxDB](#InfluxDB)
  - [Video Binary](#video-binary)
  - [Video Script](#video-script)
- [Video Range Extractor](#video-range-extractor)
  - [GPT API](#gpt-api)
  - [영상 저장](#영상-저장)
  - [S3 업로드](#s3-업로드)
- [Cloud Storage](#cloud-storage)
- [YouTube Upload](#youtube-upload)

## Architecture



## Kafka Producer
### Video Stream
### Live Chatting API

## Kafka Streams

## Kafka Broker

## Kafka Consumer
### Spark
### Data Preprocessor

## InfluxDB
### Video Binary
### Video Script

## Video Range Extractor

영상 범위 추출 어플리케이션은 채팅 빈도가 높아진 시점을 명장면 타임스탬프로 식별하고, 이 기준을 바탕으로 전후 10분에 해당하는 영상 대본을 추출한다. 이후, 추출된 대본을 GPT API에 요청하여 해당 장면의 시작 및 종료 타임스탬프와 제목을 받아온다. 마지막으로, 이 정보를 활용하여 지정된 영상 구간을 추출하고, 결과를 mp4 파일로 저장한다.

### GPT API
영상의 범위를 추출하기 위해 GPT API를 사용한다. GPT API는 영상의 대본을 입력받아 해당 대본의 시작 및 종료 타임스탬프와 제목을 반환한다. 이렇게 반환된 제목으로 영상의 특정 구간을 저장한다.

### 영상 저장
영상의 byte array를 받아 해당 영상의 특정 구간을 추출하여 먼저 ts (transport stream) 파일로 저장한다. 이후, ts 파일을 mp4 파일로 변환하여 저장한다.

### S3 업로드
추출된 영상은 S3에 업로드된다. S3에 업로드된 영상은 자동으로 S3 트리거를 통해 YouTube에 업로드한다.

## Cloud Storage
## YouTube Upload