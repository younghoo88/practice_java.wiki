## 불변 객체로 만드는 방법

Game 클래스의 startTime 필드는 내부의 Date 객체를 외부에서 조작할 수 있기 때문에 악의적인 클라이언트 코드가 값을 수정할 수 있다. 따라서 endTime 필드처럼 `방어복사기법`을 사용하여 새로운 객체를 생성, 반환하도록 구현하는 것이 바람직하다.

    public class Game {
        private final Date startTime;
        private final Date endTime;
        
        public Game(Date startTime, Date endTime) {
            this.startTime = startTime;
            /**
             * 
             */
            this.endTime = new Date(this.endTime.getTime());
        }
        
        /**
         * 일단 
         */

        public Date getStartTime() {
            return this.startTime;
        }

        public Date getEndTime() {
            return new Date(this.endTime.getTime()); // endTime 필드를 보호하기 위해 익명 Date 객체를 리턴한다.
        }
    }
    
    