# cse434-project initial plan

11/05 meeting

## Stories

> http://pl.postech.ac.kr/~gla/cs434/slide2021/project.sorting.pdf
> 

### Sort/Partition

master x

### Shuffle

master 필요

### Merge

master x

### Sampling

master 필요

### Protocol (Command)

Master ↔ Slave 통신 (커맨드 (i.e. set sample range 커맨드))

protobuf, netty

### Test

- 전체적인 system test
- 각각 unit test

## Milestones

### Milestone 1

- 전체적인 시스템 테스트 (완전한건 아니더라도 대략적인 구조)
- 인풋 데이터 생성
- 전체적인 디자인 (클래스, function spec 작성) / documentation / master

### Milestone 2

- execute master
- workers can connect to master
- learn to use a network library
    - protobuf, netty

### Milestone 3

- sampling
    - workers send sample data to master
    - master can distribute partition
- sorting/partitioning

### Milestone 4

- master/workers run okay

## WBS

[https://docs.google.com/spreadsheets/d/1s0Im_DCX9VA54XOdUpv0ExUlkNBncT5mBpUnuwMDuzU/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1s0Im_DCX9VA54XOdUpv0ExUlkNBncT5mBpUnuwMDuzU/edit?usp=sharing)