# for-loop V.S. hard-coding

제한된 몇 가지 경우의 수를 계산하는 상황:
* 경우에 수에 대한 배열을 선언하고, for-loop으로 처리하면 코드는 훨씬 간결하다 (but 유지보수 측면에서 더 유리하다).
* 그러나, 해당 경우의 수를 나열하여 hard-coding한다면, 속도가 더 빨라진다.

**Example 1: p15988**

경우의 수 = [1,2,3] 인 경우,

* for-loop: for num in nums: dp[i] = dp[i-num] + dp[i]
> When I used for-loop for the problem p15988, it took ~932 ms
* hard-coding: dp[i] = dp[i-1] + dp[i-2] + dp[i-3] + dp[i]
> Instead, if I used hard-coding, then it took ~500 ms

**Conclusions and Discussion**

nums 배열에 접근해서 값을 가져오는 것 보다는 1, 2, 3을 명시적으로 작성하는 것이 속도 향상에 큰 기여를 하는 듯 보인다. <br>
하지만, 실질적으로는 0.5초 차이가 발생하는 것이므로... 일반적인 개발 상황에서는 간결한 코드가 더 좋을 듯 하다.