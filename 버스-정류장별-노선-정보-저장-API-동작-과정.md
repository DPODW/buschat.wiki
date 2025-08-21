소요시간이 큰 **[버스 정류장별 노선 정보 저장 API]** 의 동작 과정을 설명한 글 입니다.
<br>

***
**시간 소요의 원인**
1. 저장할때 마다 외부 API 를 호출합니다.
2. DB에 저장된 모든 노선 정보를 하나씩 반복 + 처리 합니다.

***
1. 버스 정류장별 노선 정보 저장 API 최초 분기점 (저장 / 수정)
* 현재는 저장으로 진행됩니다.
```java
        if(busStopInfoRepo.countByBusStopRouteIdListIsNotNull()==0){
          /// BusStopRouteIdList (정류장별 노선 정보가 담기는 필드) 가 0 이면 저장 진행

            log.info("정류장 정차 노선 정보 저장 시작. . .");
            for (int i = 1; i <=busRouteTotalApi; i++) {
            /// busRouteTotalApi : Api에서 제공한 모든 노선 개수. 모든 노선을 알맞는 정류장에 넣어야하기 때문에, 모든 노선 개수만큼 반복해야한다.

                List<BusRouteRoadInfoDto> busRouteRoadInfoDtoList = getBusRouteRoadInfoList(i);
                /// getBusRouteRoadInfoList(i) : 노선의 모든 정류장을 반환하는 메소드.  
                /// EX) BusRouteRoadInfoDto : 111 노선의 첫번째 정류장 . . . 20번째 정류장 (끝) => 20개의 List<BusRouteRoadInfoDto> 로 최종 반환
                /// getBusRouteRoadInfoList(i) 내부 동작 과정 아래에 추가.

                for(BusRouteRoadInfoDto busRouteRoadInfoDto : busRouteRoadInfoDtoList){
                // 위에서 반환된 List<BusRouteRoadInfoDto> 에서 요소를 하나씩 가져온다.
                // 가져온 요소를 saveBusStopRoute 메소드에 전달한다. (BUSSTOP_INFO 테이블의 BUSSTOP_ROUTE_ID 에 저장하는 기능)
                    busStopRouteRepo.saveBusStopRoute(busRouteRoadInfoDto);
                }
            }
        }else{
            log.info("정류장 정차 노선 정보 업데이트 시작. . .");
            for (int i = 1; i <=busRouteTotalApi; i++) {
                List<BusRouteRoadInfoDto> busRouteRoadInfoDtoList = getBusRouteRoadInfoList(i);
                for(BusRouteRoadInfoDto busRouteRoadInfoDto : busRouteRoadInfoDtoList){
                    busStopRouteRepo.updateBusStopRoute(busRouteRoadInfoDto);
                }
            }
        }

```


***
2. getBusRouteRoadInfoList 메소드
* 노선의 모든 정류장을 반환하는 메소드.  

```java
private List<BusRouteRoadInfoDto> getBusRouteRoadInfoList(long i) {
        BusRouteInfoDto busRouteInfoDto = busInfoSearchService.searchBusRouteInfo(i);
        /// searchBusRouteInfo(i) : SEQUENCE 순서로 노선 정보를 조회하는 메소드.
        /// [Api에서 제공한 모든 노선 개수] 만큼 반복해서 i 가 증가하기 때문에, 결론적으로 모든 노선 정보를 가져온다.

        return busInfoApiService.requestBusStopRouteInfo(busRouteInfoDto.getBrtId());
        /// 노선의 모든 정류장 정보를 제공하는 requestBusStopRouteInfo (외부 API) 를 호출.
        /// 해당 api 는 노선 ID 를 검색 조건으로 사용하기 때문에, 위에서 조회한 노선 정보에서 BRT_ID 를 값으로 준다.
    }

```

<br>

* requestBusStopRouteInfo API 요청 결과 예시
* 초기형태는 아래와 같이 XML 이며, 최종적으로 LIST< DTO > 형식으로 변환 후 반환
* EX) 194000110 (노선 ID) 를 값으로 주었을때 결과
```
<list>
<row>
<RNUM>1</RNUM>
<STOPID>194019014</STOPID> /// 정류장 ID
<ROUTEID>194000110</ROUTEID> ///노선 ID 
<STOPNM>꽃바위</STOPNM> /// 정류장 이름
<BRSSEQNO>1</BRSSEQNO> /// 정류장 순번
</row>
<row>
<RNUM>2</RNUM>
<STOPID>194025007</STOPID>
<ROUTEID>194000110</ROUTEID>
<STOPNM>방어동 행정복지센터</STOPNM>
<BRSSEQNO>2</BRSSEQNO>
</row>
<row>
. . .
</list>
```

***
3. saveBusStopRoute 메소드
* 버스 정류장 정보에, 맞는 노선을 저장하는 메소드 
* QueryDSL 사용

```java
QBusStopInfo qBusStopInfo = QBusStopInfo.busStopInfo;

        queryFactory.update(qBusStopInfo)
                .where(qBusStopInfo.busStopId.eq(busRouteRoadInfoDto.getStopId()))
                .set(
                        qBusStopInfo.busStopRouteIdList,
                        new CaseBuilder()
                                .when(qBusStopInfo.busStopRouteIdList.isNull())
                                .then(busRouteRoadInfoDto.getRouteId())
                                .otherwise(qBusStopInfo.busStopRouteIdList.concat("," + busRouteRoadInfoDto.getRouteId()))
                )
                .execute();
```
* 정류장 ID가 같고, BUSSTOP_ROUTE_ID 가 NULL 이라면 새롭게 저장한다. <br>
  NULL이 아니라면,  먼저 저장된 노선에 [, 노선ID] 이렇게 이어붙힌다.

