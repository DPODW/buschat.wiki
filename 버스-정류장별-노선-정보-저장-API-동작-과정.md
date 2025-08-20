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
          # BusStopRouteIdList (정류장별 노선 정보가 담기는 필드) 가 0 이면 저장 진행

            log.info("정류장 정차 노선 정보 저장 시작. . .");
            for (int i = 1; i <=busRouteTotalApi; i++) {
            # busRouteTotalApi : Api에서 제공한 모든 노선 개수. 모든 노선을 알맞는 정류장에 넣어야하기 때문에, 모든 노선 개수만큼 반복해야한다.

                List<BusRouteRoadInfoDto> busRouteRoadInfoDtoList = getBusRouteRoadInfoList(i);
                # getBusRouteRoadInfoList(i) : 노선의 모든 정류장을 반환하는 메소드.  
                # EX) BusRouteRoadInfoDto : 111 노선의 첫번째 정류장 . . . 20번째 정류장 (끝) => 20개의 List<BusRouteRoadInfoDto> 로 최종 반환
                # getBusRouteRoadInfoList(i) 내부 동작 과정 아래에 추가.

                for(BusRouteRoadInfoDto busRouteRoadInfoDto : busRouteRoadInfoDtoList){
                # 위에서 반환된 List<BusRouteRoadInfoDto> 에서 요소를 하나씩 가져온다.
                # 가져온 요소를 saveBusStopRoute 메소드에 전달한다. (BUSSTOP_INFO 테이블의 BUSSTOP_ROUTE_ID 에 저장하는 기능)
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