
# 2024/02

* https://github.com/yeliu-deepmirror/ai-imu-dr/pull/4
* https://github.com/yeliu-deepmirror/ai-imu-dr/pull/5

* input : 5 imu datas
* output : delta car velocity
* weight : assign by the velocity
<div align="center">    
<img src="https://github.com/yeliu-deepmirror/ai-imu-dr/assets/74998488/65ecd7f2-3ed6-4c9f-835f-9045319dff40" width="30%"/>
</div>

## Tests

test trajectory : 
<div align="center">    
<img src="https://github.com/yeliu-deepmirror/ai-imu-dr/assets/74998488/e1c626c7-5229-4a24-81f2-b1e83cf50c0f" width="60%"/>
</div>

test phone session : 
<div align="center">    
<img src="https://github.com/yeliu-deepmirror/ai-imu-dr/assets/74998488/2a5c4464-3646-4138-b8fe-25c57abeafcb" width="40%"/>
</div>

delta velocity heat map :
<div align="center">    
<img src="https://github.com/yeliu-deepmirror/ai-imu-dr/assets/74998488/58470861-4bd4-4e22-b788-906f8d635133" width="40%"/>
</div>

**problem**: estimation of delta velocity is actually the same as accelerator calibration.
* As delta velocity is dv = dt * acc. since dt is constant, we set dt = 1, then dv = acc.
* as a result, this network cannot reduce draft (accumulated error in position)


**Next step** : give the current velocity estimate the next velocity.