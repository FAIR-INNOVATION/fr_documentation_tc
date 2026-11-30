機器人狀態查詢
===============

.. toctree:: 
    :maxdepth: 5

獲取當前關節位置(角度)
+++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief  獲取當前關節位置(角度)
    * @param  [in] flag 0-阻塞，1-非阻塞
    * @param  [out] jPos 六個關節位置，單位deg
    * @return  錯誤碼
    */
    errno_t  GetActualJointPosDegree(uint8_t flag, JointPos *jPos);

獲取關節反饋速度
+++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
     * @brief  獲取關節反饋速度-deg/s
     * @param  [in] flag 0-阻塞，1-非阻塞
     * @param  [out] speed 六個關節速度
     * @return  錯誤碼 
     */ 
    errno_t  GetActualJointSpeedsDegree(uint8_t flag, float speed[6]);

獲取關節反饋加速度
+++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
     * @brief  獲取關節反饋加速度-deg/s^2
     * @param  [in] flag 0-阻塞，1-非阻塞
     * @param  [out] acc 六個關節加速度
     * @return  錯誤碼 
     */ 
    errno_t  GetActualJointAccDegree(uint8_t flag, float acc[6]);   

獲取TCP指令合速度
+++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
     * @brief  獲取TCP指令合速度
     * @param  [in] flag 0-阻塞，1-非阻塞
     * @param  [out] tcp_speed 線性速度
     * @param  [out] ori_speed 姿態速度
     * @return  錯誤碼 
     */
    errno_t  GetTargetTCPCompositeSpeed(uint8_t flag, float *tcp_speed, float *ori_speed);

獲取TCP反饋合速度
+++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
     * @brief  獲取TCP反饋合速度
     * @param  [in] flag 0-阻塞，1-非阻塞
     * @param  [out] tcp_speed 線性速度
     * @param  [out] ori_speed 姿態速度
     * @return  錯誤碼 
     */ 
    errno_t  GetActualTCPCompositeSpeed(uint8_t flag, float *tcp_speed, float *ori_speed);

獲取TCP指令速度
+++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
     * @brief  獲取TCP指令速度
     * @param  [in] flag 0-阻塞，1-非阻塞
     * @param  [out] speed [x,y,z,rx,ry,rz]速度
     * @return  錯誤碼 
     */ 
    errno_t  GetTargetTCPSpeed(uint8_t flag, float speed[6]);

獲取TCP反饋速度
+++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
     * @brief  獲取TCP反饋速度
     * @param  [in] flag 0-阻塞，1-非阻塞
     * @param  [out] speed [x,y,z,rx,ry,rz]速度
     * @return  錯誤碼 
     */ 
    errno_t  GetActualTCPSpeed(uint8_t flag, float speed[6]);

獲取當前工具位姿
+++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief  獲取當前工具位姿
    * @param  [in] flag  0-阻塞，1-非阻塞
    * @param  [out] desc_pos  工具位姿
    * @return  錯誤碼
    */
    errno_t  GetActualTCPPose(uint8_t flag, DescPose *desc_pos);

獲取當前工具座標系編號
+++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief  獲取當前工具座標系編號
    * @param  [in] flag  0-阻塞，1-非阻塞
    * @param  [out] id  工具座標系編號
    * @return  錯誤碼
    */
    errno_t  GetActualTCPNum(uint8_t flag, int *id);

獲取當前工件座標系編號
+++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief  獲取當前工件座標系編號
    * @param  [in] flag  0-阻塞，1-非阻塞
    * @param  [out] id  工件座標系編號
    * @return  錯誤碼
    */
    errno_t  GetActualWObjNum(uint8_t flag, int *id);  

獲取當前末端法蘭位姿
+++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief  獲取當前末端法蘭位姿
    * @param  [in] flag  0-阻塞，1-非阻塞
    * @param  [out] desc_pos  法蘭位姿
    * @return  錯誤碼
    */
    errno_t  GetActualToolFlangePose(uint8_t flag, DescPose *desc_pos);  

獲取當前關節轉矩
++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取當前關節轉矩
    * @param  [in] flag 0-阻塞，1-非阻塞
    * @param  [out] torques 關節轉矩
    * @return  錯誤碼
    */
    errno_t  GetJointTorques(uint8_t flag, float torques[6]);

獲取系統時間
++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief  獲取系統時間
    * @param  [out] t_ms 單位ms
    * @return  錯誤碼
    */
    errno_t  GetSystemClock(float *t_ms);

同步系統時間至機器人
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取目前上位機系統時間並發送給機器人，同步系統時間（由於QNX系統限制，同步精度為分鐘級）
    * @return 錯誤碼
    */
    errno_t SetRobotTime();

設置與讀取機器人系統時間代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    void TestSetAndGetRobotTime() 
    {
    ROBOT_STATE_PKG pkg = {};
    FRRobot robot;
    robot.LoggerInit();
    robot.SetLoggerLevel(1);
    robot.SetReConnectParam(true, 30000, 500);
    int rtn = robot.RPC("192.168.58.2");
    if (rtn != 0) {
        return;
    }
    float t_ms = 0.0f;
    int ret = robot.GetSystemClock(&t_ms);
    if (ret == 0) {
        constexpr int64_t OFFSET_8H_MS = 8LL * 3600LL * 1000LL;
        int64_t rawMs = static_cast<int64_t>(t_ms);
        int64_t fixedMs = rawMs - OFFSET_8H_MS;
        std::time_t sec = static_cast<std::time_t>(fixedMs / 1000LL);
        std::tm utcTm {};
        #if defined (_WIN32) || defined (_WIN64)
            localtime_s(&utcTm, &sec);
        #else
            localtime_r(&sec, &utcTm);
        #endif
            char utcBuf[64] = { 0 };
            strftime(utcBuf, sizeof(utcBuf), "%Y-%m-%d %H:%M:%S", &utcTm);
            printf("system clock : %.0f\n", t_ms);
            printf("BEFORE UTC Time : %s\n", utcBuf);
        }
        else {
            printf("GetSystemClock failed, ret:%d\n", ret);
        }

        robot.SetRobotTime();
        robot.Sleep(1000);
        float t_ms_after = 0.0f;
        ret = robot.GetSystemClock(&t_ms_after);
        if (ret == 0) {
            printf("system clock : %.0f\n", t_ms_after);

            constexpr int64_t OFFSET_8H_MS = 8LL * 3600LL * 1000LL;
            int64_t robotMs = static_cast<int64_t>(t_ms_after);
            int64_t robotMsFixed = robotMs - OFFSET_8H_MS;

            auto nowSys = std::chrono::system_clock::now();
            int64_t pcMs = std::chrono::duration_cast<std::chrono::milliseconds>(nowSys.time_since_epoch()).count();
            constexpr int64_t MS_PER_MINUTE = 60LL * 1000LL;
            bool isConsistent = ((robotMsFixed / MS_PER_MINUTE) == (pcMs / MS_PER_MINUTE));

            std::time_t robotSec = robotMsFixed / 1000LL;
            std::tm robotTm {};
        #if defined (_WIN32) || defined (_WIN64)
            localtime_s(&robotTm, &robotSec);
        #else
            localtime_r(&robotSec, &robotTm);
        #endif

            std::time_t pcSec = pcMs / 1000LL;
            std::tm pcTm {};
        #if defined (_WIN32) || defined (_WIN64)
            localtime_s(&pcTm, &pcSec);
        #else
            localtime_r(&pcSec, &pcTm);
        #endif

        char pcBuf[64] = { 0 };
        char robotBuf[64] = { 0 };
        strftime(pcBuf, sizeof(pcBuf), "%Y-%m-%d %H:%M", &pcTm);
        strftime(robotBuf, sizeof(robotBuf), "%Y-%m-%d %H:%M", &robotTm);
        if (isConsistent) {
        printf("Consistent | PC time: %s | Robot time: %s\n", pcBuf, robotBuf);
        }
        else {
        printf("[Inconsistent] | PC time: %s | Robot time: %s\n", pcBuf, robotBuf);
        }
    }
    else {
        printf("GetSystemClock failed, ret:%d\n", ret);
    }
    robot.Sleep(1000);
    robot.CloseRPC();
    robot.Sleep(1000);
    }

查詢機器人運動是否完成
++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief  查詢機器人運動是否完成
    * @param  [out]  state  0-未完成，1-完成
    * @return  錯誤碼
    */   
    errno_t  GetRobotMotionDone(uint8_t *state);

查詢機器人運動隊列緩存長度
++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
     * @brief  查詢機器人運動隊列緩存長度
     * @param  [out]  len  緩存長度
     * @return  錯誤碼
     */ 
    errno_t  GetMotionQueueLength(int *len);

獲取機器人急停狀態
+++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取機器人急停狀態
    * @param [out] state 急停狀態，0-非急停，1-急停
    * @return 錯誤碼 
    */
    errno_t GetRobotEmergencyStopState(uint8_t *state);

獲取SDK與機器人的通訊狀態
+++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取SDK與機器人的通訊狀態
    * @param [out] state 通訊狀態，0-通訊正常，1-通訊異常
    */
    errno_t GetSDKComState(int *state);

獲取安全停止信號
+++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取安全停止信號
    * @param [out] si0_state 安全停止信號SI0，0-無效，1-有效
    * @param [out] si1_state 安全停止信號SI1，0-無效，1-有效
    */
    errno_t GetSafetyStopState(uint8_t *si0_state, uint8_t *si1_state);

獲取機器人關節驅動器溫度(℃)
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取機器人關節驅動器溫度(℃)
    * @return 錯誤碼
    */
    errno_t GetJointDriverTemperature(double temperature[]);

獲取機器人關節驅動器扭矩(Nm)
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取機器人關節驅動器扭矩(Nm)
    * @return 錯誤碼
    */
    errno_t GetJointDriverTorque(double torque[]);
        
獲取機器人實時狀態結構體
++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.3.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取機器人實時狀態結構體
    * @param [out] pkg 機器人實時狀態結構體
    * @return 錯誤碼
    */
    errno_t GetRobotRealTimeState(ROBOT_STATE_PKG *pkg);

機器人狀態查詢代碼示例
+++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos: 

    int TestGetStatus(void)
    {
      ROBOT_STATE_PKG pkg = {};
      FRRobot robot;
      robot.LoggerInit();
      robot.SetLoggerLevel(1);
      int rtn = robot.RPC("192.168.58.2");
      if (rtn != 0)
      {
        return -1;
      }
      robot.SetReConnectParam(true, 30000, 500);
      float yangle, zangle;
      robot.GetRobotInstallAngle(&yangle, &zangle);
      printf("yangle:%f,zangle:%f\n", yangle, zangle);
      JointPos j_deg = {};
      robot.GetActualJointPosDegree(0, &j_deg);
      printf("joint pos deg:%f,%f,%f,%f,%f,%f\n", j_deg.jPos[0], j_deg.jPos[1], j_deg.jPos[2], j_deg.jPos[3], j_deg.jPos[4], j_deg.jPos[5]);
      float jointSpeed[6] = { 0.0 };
      robot.GetActualJointSpeedsDegree(0, jointSpeed);
      printf("joint speeds deg:%f,%f,%f,%f,%f,%f\n", jointSpeed[0], jointSpeed[1], jointSpeed[2], jointSpeed[3], jointSpeed[4], jointSpeed[5]);
      float jointAcc[6] = { 0.0 };
      robot.GetActualJointAccDegree(0, jointAcc);
      printf("joint acc deg:%f,%f,%f,%f,%f,%f\n", jointAcc[0], jointAcc[1], jointAcc[2], jointAcc[3], jointAcc[4], jointAcc[5]);
      float tcp_speed = 0.0;
      float ori_speed = 0.0;
      robot.GetTargetTCPCompositeSpeed(0, &tcp_speed, &ori_speed);
      printf("GetTargetTCPCompositeSpeed tcp %f; ori %f\n", tcp_speed, ori_speed);
      robot.GetActualTCPCompositeSpeed(0, &tcp_speed, &ori_speed);
      printf("GetActualTCPCompositeSpeed tcp %f; ori %f\n", tcp_speed, ori_speed);
      float targetSpeed[6] = { 0.0 };
      robot.GetTargetTCPSpeed(0, targetSpeed);
      printf("GetTargetTCPSpeed %f,%f,%f,%f,%f,%f\n", targetSpeed[0], targetSpeed[1], targetSpeed[2], targetSpeed[3], targetSpeed[4], targetSpeed[5]);
      float actualSpeed[6] = { 0.0 };
      robot.GetActualTCPSpeed(0, actualSpeed);
      printf("GetTargetTCPSpeed %f,%f,%f,%f,%f,%f\n", actualSpeed[0], actualSpeed[1], actualSpeed[2], actualSpeed[3], actualSpeed[4], actualSpeed[5]);
      DescPose tcp = {};
      robot.GetActualTCPPose(0, &tcp);
      printf("tcp pose:%f,%f,%f,%f,%f,%f\n", tcp.tran.x, tcp.tran.y, tcp.tran.z, tcp.rpy.rx, tcp.rpy.ry, tcp.rpy.rz);
      DescPose flange = {};
      robot.GetActualToolFlangePose(0, &flange);
      printf("flange pose:%f,%f,%f,%f,%f,%f\n", flange.tran.x, flange.tran.y, flange.tran.z, flange.rpy.rx, flange.rpy.ry, flange.rpy.rz);
      int id = 0;
      robot.GetActualTCPNum(0, &id);
      printf("tcp num:%d\n", id);
      robot.GetActualWObjNum(0, &id);
      printf("wobj num:%d\n", id);
      float jtorque[6] = { 0.0 };
      robot.GetJointTorques(0, jtorque);
      printf("torques:%f,%f,%f,%f,%f,%f\n", jtorque[0], jtorque[1], jtorque[2], jtorque[3], jtorque[4], jtorque[5]);
      float t_ms = 0.0;
      robot.GetSystemClock(&t_ms);
      printf("system clock:%f\n", t_ms);
      int config = 0;
      robot.GetRobotCurJointsConfig(&config);
      printf("joint config:%d\n", config);
      uint8_t motionDone = 0;
      robot.GetRobotMotionDone(&motionDone);
      printf("GetRobotMotionDone :%d\n", motionDone);
      int len = 0;
      robot.GetMotionQueueLength(&len);
      printf("GetMotionQueueLength :%d\n", len);
      uint8_t emergState = 0;
      robot.GetRobotEmergencyStopState(&emergState);
      printf("GetRobotEmergencyStopState :%d\n", emergState);
      int comstate = 0;
      robot.GetSDKComState(&comstate);
      printf("GetSDKComState :%d\n", comstate);
      uint8_t si0_state, si1_state;
      robot.GetSafetyStopState(&si0_state, &si1_state);
      printf("GetSafetyStopState :%d %d\n", si0_state, si1_state);
      double temp[6] = { 0.0 };
      robot.GetJointDriverTemperature(temp);
      printf("Temperature:%f,%f,%f,%f,%f,%f\n", temp[0], temp[1], temp[2], temp[3], temp[4], temp[5]);
      double torque[6] = { 0.0 };
      robot.GetJointDriverTorque(torque);
      printf("torque:%f,%f,%f,%f,%f,%f\n", torque[0], torque[1], torque[2], torque[3], torque[4], torque[5]);
      robot.GetRobotRealTimeState(&pkg);
      robot.CloseRPC();
      return 0;
    }

逆運動學求解
+++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief  逆運動學求解
    * @param  [in] type 0-絕對位姿(基座標系)，1-增量位姿(基座標系)，2-增量位姿(工具座標系)
    * @param  [in] desc_pos 笛卡爾位姿
    * @param  [in] config 關節空間配置，[-1]-參考當前關節位置解算，[0~7]-依據特定關節空間配置求解
    * @param  [out] joint_pos 關節位置
    * @return  錯誤碼
    */
    errno_t  GetInverseKin(int type, DescPose *desc_pos, int config, JointPos *joint_pos);

逆運動學求解(參考位置)
++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief  逆運動學求解，參考指定關節位置求解
    * @param  [in] type 0-絕對位姿(基座標系)，1-增量位姿(基座標系)，2-增量位姿(工具座標系)
    * @param  [in] desc_pos 笛卡爾位姿
    * @param  [in] joint_pos_ref 參考關節位置
    * @param  [out] joint_pos 關節位置
    * @return  錯誤碼
    */   
    errno_t  GetInverseKinRef(int type, DescPose *desc_pos, JointPos *joint_pos_ref, JointPos *joint_pos);

逆運動學求解，笛卡爾空間包含擴展軸位置
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief 逆運動學求解，笛卡爾空間包含擴展軸位置
    * @param [in] type 0-絕對位姿(基座標系)，1-增量位姿(基座標系)，2-增量位姿(工具座標系)
    * @param [in] desc_pos 笛卡爾位姿
    * @param [in] exaxis 擴展軸位置
    * @param [in] tool 工具號
    * @param [in] workPiece 工件號
    * @param [out] joint_pos 關節位置
    * @param [in] config 關節空間配置，[-1]-參考目前關節位置解算，[0~7]-依據特定關節空間配置求解
    * @return 錯誤碼
    */
    errno_t GetInverseKinExaxis(int type, DescPose desc_pos, ExaxisPos exaxis, int tool, int workPiece, JointPos& joint_pos, int config = -1);

逆運動學求解包含擴展軸位置程式碼範例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    int TestInverseKinExaxis()
    {
        ROBOT_STATE_PKG pkg = {};
        FRRobot robot;
        robot.LoggerInit();
        robot.SetLoggerLevel(1);
        int rtn = robot.RPC("192.168.58.2");
        if (rtn != 0)
        {
            return 0;
        }
        robot.SetReConnectParam(true, 30000, 500);
        DescPose desc(99.957, -0.002, 29.994, -176.569, -6.757, -167.462);
        ExaxisPos exaxis(100.0, 0.0, 0.0, 0.0);
        JointPos jointPos = {};
        DescPose offsetPos = {};
        robot.GetRobotRealTimeState(&pkg);
        int toolnum = pkg.tool;
        int workPcsNum = pkg.user;
        robot.GetInverseKinExaxis(0, desc, exaxis, toolnum, workPcsNum, jointPos);
        printf("GetInverseKinExaxis joint is %f, %f, %f, %f, %f, %f\n", jointPos.jPos[0], jointPos.jPos[1], jointPos.jPos[2], jointPos.jPos[3], jointPos.jPos[4], jointPos.jPos[5]);
        robot.ExtAxisMove(exaxis, 100, -1);
        robot.MoveJ(&jointPos, &desc, toolnum, workPcsNum, 100.0, 100.0, 100.0, &exaxis, -1, 0, &offsetPos);
        robot.CloseRPC();
        robot.Sleep(9999999);
        return 0;
    }

獲取逆運動學是否有解
++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief  逆運動學求解，參考指定關節位置判斷是否有解
    * @param  [in] type 0-絕對位姿(基座標系)，1-增量位姿(基座標系)，2-增量位姿(工具座標系)
    * @param  [in] desc_pos 笛卡爾位姿
    * @param  [in] joint_pos_ref 參考關節位置
    * @param  [out] result 0-無解，1-有解
    * @return  錯誤碼
    */   
    errno_t  GetInverseKinHasSolution(int type, DescPose *desc_pos, JointPos *joint_pos_ref, uint8_t *result);

取得機器人8組逆解
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief 取得機器人8組逆解
    * @param [in] tcfPose 笛卡爾位姿
    * @param [in] tool 工具座標系
    * @param [in] workpiece 工件座標系
    * @param [in] exPos 擴展軸位置
    * @param [out] jointPos 輸出8組關節角度
    * @return 錯誤碼
    */
    errno_t TCFToAllJoint(DescPose tcfPose, int tool, int workpiece, ExaxisPos exPos, std::vector<JointPos>& jointPos);

取得機器人8組逆解程式碼範例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    int TestTCFToAllJoint()
    {
        ROBOT_STATE_PKG pkg = {};
        FRRobot robot;
        robot.LoggerInit();
        robot.SetLoggerLevel(1);
        robot.SetReConnectParam(true, 30000, 500);
        int rtn = robot.RPC("192.168.58.2");
        if (rtn != 0)
        {
            return -1;
        }
        DescPose curTcp(0, 0, 0, 0, 0, 0);
        rtn = robot.GetActualTCPPose(1, &curTcp);
        if (rtn != 0)
        {
            return rtn;
        }
        std::cout << std::fixed << std::setprecision(3);
        std::cout << "cur TCF: x=" << curTcp.tran.x << ", y=" << curTcp.tran.y << ", z=" << curTcp.tran.z << ", "
            << "a=" << curTcp.rpy.rx << ", b=" << curTcp.rpy.ry << ", c=" << curTcp.rpy.rz << std::endl;
        ExaxisPos exPos(0, 0, 0, 0);
        std::vector<JointPos> allJoints(8, JointPos(0, 0, 0, 0, 0, 0));
        rtn = robot.TCFToAllJoint(curTcp, 0, 0, exPos, allJoints);
        if (rtn != 0)
        {
            return rtn;
        }
        for (int i = 0; i < 8; i++)
        {
            JointPos joint = allJoints[i];
            std::cout << "JOINT" << (i + 1) << ": "
                << "j1=" << joint.jPos[0] << ", j2=" << joint.jPos[1] << ", j3=" << joint.jPos[2] << ", "
                << "j4=" << joint.jPos[3] << ", j5=" << joint.jPos[4] << ", j6=" << joint.jPos[5] << std::endl;
            DescPose pos(0, 0, 0, 0, 0, 0);
            rtn = robot.GetForwardKin(&joint, &pos);
            if (rtn != 0)
            {
                continue;
            }
            std::cout << "POS" << (i + 1) << ": "
                << "x=" << pos.tran.x << ", y=" << pos.tran.y << ", z=" << pos.tran.z << ", "
                << "a=" << pos.rpy.rx << ", b=" << pos.rpy.ry << ", c=" << pos.rpy.rz << std::endl;
        }
        return 0;
    }

正運動學求解
++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
    * @brief  正運動學求解
    * @param  [in] joint_pos 關節位置
    * @param  [out] desc_pos 笛卡爾位姿
    * @return  錯誤碼
    */
    errno_t  GetForwardKin(JointPos *joint_pos, DescPose *desc_pos);

機器人正逆運動學計算代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    int TestInverseKin(void)
    {
      ROBOT_STATE_PKG pkg = {};
      FRRobot robot;
      robot.LoggerInit();
      robot.SetLoggerLevel(1);
      int rtn = robot.RPC("192.168.58.2");
      if (rtn != 0)
      {
        return -1;
      }
      robot.SetReConnectParam(true, 30000, 500);
      JointPos j1(-11.904, -99.669, 117.473, -108.616, -91.726, 74.256);
      DescPose desc_pos1(-419.524, -13.000, 351.569, -178.118, 0.314, 3.833);
      JointPos inverseRtn = {};
      robot.GetInverseKin(0, &desc_pos1, -1, &inverseRtn);
      printf("dcs1 GetInverseKin rtn is %f %f %f %f %f %f \n", inverseRtn.jPos[0], inverseRtn.jPos[1], inverseRtn.jPos[2], inverseRtn.jPos[3], inverseRtn.jPos[4], inverseRtn.jPos[5]);
      robot.GetInverseKinRef(0, &desc_pos1, &j1, &inverseRtn);
      printf("dcs1 GetInverseKinRef rtn is %f %f %f %f %f %f \n", inverseRtn.jPos[0], inverseRtn.jPos[1], inverseRtn.jPos[2], inverseRtn.jPos[3], inverseRtn.jPos[4], inverseRtn.jPos[5]);
      uint8_t hasResut = 0;
      robot.GetInverseKinHasSolution(0, &desc_pos1, &j1, &hasResut);
      printf("dcs1 GetInverseKinRef result %d\n", hasResut);
      DescPose forwordResult = {};
      robot.GetForwardKin(&j1, &forwordResult);
      printf("jpos1 forwordResult rtn is %f %f %f %f %f %f \n", forwordResult.tran.x, forwordResult.tran.y, forwordResult.tran.z, forwordResult.rpy.rx, forwordResult.rpy.ry, forwordResult.rpy.rz);
      robot.CloseRPC();
      return 0;
    }

查詢機器人示教管理點位數據
++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
     * @brief  查詢機器人示教管理點位數據
     * @param  [in]  name  點位名
     * @param  [out]  data   點位數據
     * @return  錯誤碼
     */ 
    errno_t  GetRobotTeachingPoint(char name[64], float data[20]);

獲取機器人DH參數補償值
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取機器人DH參數補償值
    * @param [out] dhCompensation 機器人DH參數補償值(mm) [cmpstD1,cmpstA2,cmpstA3,cmpstD4,cmpstD5,cmpstD6]
    * @return 錯誤碼
    */
    errno_t GetDHCompensation(double dhCompensation[6]);

獲取控制箱SN碼
+++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.2.1-3.8.1

.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取控制箱SN碼
    * @param [out] SNCode 控制箱SN碼
    * @return 錯誤碼
    */
    errno_t GetRobotSN(std::string& SNCode);

查詢機器人示教管理點位數據代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    int TestGetTeachPoint(void)
    {
      ROBOT_STATE_PKG pkg = {};
      FRRobot robot;
      robot.LoggerInit();
      robot.SetLoggerLevel(1);
      int rtn = robot.RPC("192.168.58.2");
      if (rtn != 0)
      {
        return -1;
      }
      robot.SetReConnectParam(true, 30000, 500);
      char name[64] = "P1";
      float data[20] = { 0 };
      rtn = robot.GetRobotTeachingPoint(name, data);
      printf(" %d name is: %s \n", rtn, name);
      for (int i = 0; i < 20; i++)
      {
        printf("data is: %f \n", data[i]);
      }
      int que_len = 0;
      rtn = robot.GetMotionQueueLength(&que_len);
      printf("GetMotionQueueLength rtn is: %d, queue length is: %d \n", rtn, que_len);
      double dh[6] = { 0 };
      int retval = 0;
      retval = robot.GetDHCompensation(dh);
      cout << "retval is: " << retval << endl;
      cout << "dh is: " << dh[0] << " " << dh[1] << " " << dh[2] << " " << dh[3] << " " << dh[4] << " " << dh[5] << endl;
      string SN = "";
      robot.GetRobotSN(SN);
      cout << "robot SN is " << SN << endl;
      robot.CloseRPC();
      return 0;
    }

根據編號獲取工具座標系
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionchanged:: C++SDK-v3.9.8
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 根據編號獲取工具座標系
    * @param [in] id 工具座標系編號
    * @param [out] coord 座標系數值
    * @param [out] type 工具類型 0-工具；1-感測器
    * @param [out] install 安裝位置 0-機器人末端；1-機器人外部
    * @param [out] toolID 工具ID 
    * @param [out] loadNo 負載編號
    * @return 錯誤碼
    */
    errno_t GetToolCoordWithID(int id, DescPose& coord, int& type, int& install, int& toolID, int& loadNo);

根據編號獲取工件座標系
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionchanged:: C++SDK-v3.9.8
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 根據編號獲取工件座標系
    * @param [in] id 工件座標系編號
    * @param [out] coord 座標系數值
    * @param [out] refFrame 參考座標系
    * @return 錯誤碼
    */
    errno_t GetWObjCoordWithID(int id, DescPose& coord, int& refFrame);
    
根據編號獲取外部工具座標系
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionchanged:: C++SDK-v3.9.8
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 根據編號獲取外部工具座標系
    * @param [in] id 外部工具座標系編號，20-39對應外部工具座標系0-19
    * @param [out] coord 機器人外部固定工具TCP位姿
    * @param [out] tcoord 機器人末端安裝工件座標系位姿
    * @return 錯誤碼
    */
    errno_t GetExToolCoordWithID(int id, DescPose& coord, DescPose& tcoord);
    
根據編號獲取擴展軸座標系
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionchanged:: C++SDK-v3.9.8
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 根據編號獲取擴展軸座標系
    * @param [in] id 外部工具座標系編號
    * @param [out] coord 座標系數值
    * @param [out] axisCoordNum 擴展軸號；bit0-bit3對應擴展軸1-擴展軸4；如axisCoordNum值為3，對應應用擴展軸[1，2]
    * @param [out] calibFlag 標定標誌；0-未標定；1-已標定
    * @return 錯誤碼
    */
    errno_t GetExAxisCoordWithID(int id, DescPose& coord, int& axisCoordNum, int& calibFlag);

根據編號取得負載質量及質心
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v3.8.6
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 根據編號取得負載質量及質心
    * @param [in] id 負載編號
    * @param [out] weight 負載質量
    * @param [out] cog 負載質心
    * @return 錯誤碼
    */
    errno_t GetTargetPayloadWithID(int id, double& weight, DescTran& cog);
    
取得目前工具座標系
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v3.8.6
    
.. code-block:: c++
    :linenos:
    
    /**
    * @brief 取得目前工具座標系
    * @param [out] coord 座標係數值
    * @return 錯誤碼
    */
    errno_t GetCurToolCoord(DescPose& coord);
        
取得目前工件座標系
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v3.8.6
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 取得目前工件座標系
    * @param [out] coord 座標係數值
    * @return 錯誤碼
    */
    errno_t GetCurWObjCoord(DescPose& coord);
            
取得目前外部工具座標系
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v3.8.6
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 取得目前外部工具座標系
    * @param [out] coord 座標係數值
    * @return 錯誤碼
    */
    errno_t GetCurExToolCoord(DescPose& coord);
                
取得目前擴充軸座標系
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v3.8.6
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 取得目前擴充軸座標系
    * @param [out] coord 座標係數值
    * @return 錯誤碼
    */
    errno_t GetCurExAxisCoord(DescPose& coord);

取得機器人座標系及負載程式碼範例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v3.8.6
    
.. code-block:: c++
    :linenos:

    int TestCoord()
    {
        ROBOT_STATE_PKG pkg = {};
        FRRobot robot;
        robot.LoggerInit();
        robot.SetLoggerLevel(1);
        int rtn = robot.RPC("192.168.58.2");
        if (rtn != 0)
        {
            return 0;
        }
        robot.SetReConnectParam(true, 30000, 500);
        robot.Sleep(2000);
        int id = 1;
        DescPose toolCoord = {};
        DescPose extoolCoord = {};
        DescPose exworkpieceCoord = {};
        DescPose wobjCoord = {};
        DescPose exAxisCoord = {};
        int type = 0, install = 0, toolID = 0, loadNo = 0;
        robot.GetToolCoordWithID(id, toolCoord, type, install, toolID, loadNo);
        printf("GetToolCoordWithID %d, %f %f %f %f %f %f,  type = %d, install = %d, toolID = %d, loadNo = %d\n", id,
            toolCoord.tran.x, toolCoord.tran.y, toolCoord.tran.z,
            toolCoord.rpy.rx, toolCoord.rpy.ry, toolCoord.rpy.rz, type, install, toolID, loadNo);
        int refFrame = 0;
        robot.GetWObjCoordWithID(id, wobjCoord, refFrame);
        printf("GetWObjCoordWithID %d, %f %f %f %f %f %f, refFrame = %d\n", id,
            wobjCoord.tran.x, wobjCoord.tran.y, wobjCoord.tran.z,
            wobjCoord.rpy.rx, wobjCoord.rpy.ry, wobjCoord.rpy.rz, refFrame);
        robot.GetExToolCoordWithID(21, extoolCoord, exworkpieceCoord);
        printf("GetExToolCoordWithID %d, %f %f %f %f %f %f\n", id,
            extoolCoord.tran.x, extoolCoord.tran.y, extoolCoord.tran.z,
            extoolCoord.rpy.rx, extoolCoord.rpy.ry, extoolCoord.rpy.rz,
            exworkpieceCoord.tran.x, exworkpieceCoord.tran.y, exworkpieceCoord.tran.z,
            exworkpieceCoord.rpy.rx, exworkpieceCoord.rpy.ry, exworkpieceCoord.rpy.rz);
        int axisCoordNum = 0, calibFlag = 0;
        robot.GetExAxisCoordWithID(id, exAxisCoord, axisCoordNum, calibFlag);
        printf("GetExAxisCoordWithID %d, %f %f %f %f %f %f, axisCoordNum = %d, calibFlag = %d\n", id,
            exAxisCoord.tran.x, exAxisCoord.tran.y, exAxisCoord.tran.z,
            exAxisCoord.rpy.rx, exAxisCoord.rpy.ry, exAxisCoord.rpy.rz, axisCoordNum, calibFlag);
        double weight = 0.0;
        DescTran cog = {};
        robot.GetTargetPayloadWithID(id, weight, cog);
        printf("GetTargetPayloadWithID %d, %f %f %f %f\n", id, weight,
            cog.x, cog.y, cog.z);
        robot.GetCurToolCoord(toolCoord);
        printf("GetCurToolCoord %f %f %f %f %f %f\n",
            toolCoord.tran.x, toolCoord.tran.y, toolCoord.tran.z,
            toolCoord.rpy.rx, toolCoord.rpy.ry, toolCoord.rpy.rz);
        robot.GetCurWObjCoord(wobjCoord);
        printf("GetCurWObjCoord %f %f %f %f %f %f\n",
            wobjCoord.tran.x, wobjCoord.tran.y, wobjCoord.tran.z,
            wobjCoord.rpy.rx, wobjCoord.rpy.ry, wobjCoord.rpy.rz);
        robot.GetCurExToolCoord(extoolCoord);
        printf("GetExToolCoordWithID %f %f %f %f %f %f\n",
            extoolCoord.tran.x, extoolCoord.tran.y, extoolCoord.tran.z,
            extoolCoord.rpy.rx, extoolCoord.rpy.ry, extoolCoord.rpy.rz);
        robot.GetCurExAxisCoord(exAxisCoord);
        printf("GetCurExAxisCoord %f %f %f %f %f %f\n",
            exAxisCoord.tran.x, exAxisCoord.tran.y, exAxisCoord.tran.z,
            exAxisCoord.rpy.rx, exAxisCoord.rpy.ry, exAxisCoord.rpy.rz);
        float weightT = 0.0;
        DescTran cogT = {};
        robot.GetTargetPayload(0, &weightT);
        robot.GetTargetPayloadCog(0, &cogT);
        printf("GetTargetPayload %f %f %f %f\n", weightT,
            cogT.x, cogT.y, cogT.z);
        DescPose coordSet(0, 1, 2, 3, 4, 5);
        robot.SetToolCoord(1, &coordSet, 0, 0, 1, 0);
        robot.SetWObjCoord(1, &coordSet, 0);
        robot.SetLoadWeight(1, 1.3);
        //DescTran cog = {};
        cog.x = 10;
        cog.y = 20;
        cog.z = 30;
        robot.SetLoadCoord(1, &cog);
        DescPose etcp(0, 0, 100, 0, 0, 0);
        DescPose etool(0, 0, 50, 0, 0, 0);
        rtn = robot.SetExToolCoord(21, &etcp, &etool);
        printf("SetExToolCoord rtn is %d\n", rtn);
        robot.ExtAxisActiveECoordSys(1, 1, coordSet, 1);
        robot.CloseRPC();
        return 0;
    }

獲取機器人DH補償模型
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取機器人DH補償模型
    * @param [out] mode 0-DH1.0；1-DH2.0
    * @return 錯誤碼
    */
    errno_t GetDHCompenMode(int& mode);

獲取機器人DH2.0參數
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取機器人DH2.0參數
    * @param [out] d 連桿偏距(mm)
    * @param [out] a 連桿長度(mm)
    * @param [out] alpha 連桿扭角(°)
    * @param [out] beta 連桿偏角(°)
    * @param [out] theta 關節零位(°)
    * @return 錯誤碼
    */
    errno_t GetDHAllParam(double d[6], double a[6], double alpha[6], double beta[6], double theta[6]);

獲取機器人DH補償模型及DH2.0參數代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    int TestGetRobotDHParam()
    {
        ROBOT_STATE_PKG pkg = {};
        FRRobot robot;
        robot.LoggerInit();
        robot.SetLoggerLevel(1);
        robot.SetReConnectParam(true, 30000, 500);
        int rtn = robot.RPC("192.168.58.2");
        if (rtn != 0)
        {
            return -1;
        }
        int compenMode = 0;
        robot.GetDHCompenMode(compenMode);
        printf("GetDHCompenMode %d\n", compenMode);
        if (compenMode == 0)
        {
            double dh[6] = { 0 };
            int retval = 0;
            retval = robot.GetDHCompensation(dh);
            cout << "retval is: " << retval << endl;
            cout << "dh is: " << dh[0] << " " << dh[1] << " " << dh[2] << " " << dh[3] << " " << dh[4] << " " << dh[5] << endl;
        }
        else if (compenMode == 1)
        {
            double d[6] = { 0.0 }, a[6] = { 0.0 }, alpha[6] = { 0.0 }, beta[6] = { 0.0 }, theta[6] = { 0.0 };
            robot.GetDHAllParam(d, a, alpha, beta, theta);
            printf("GetDHAllParam d   %f %f %f %f %f %f\n", d[0], d[1], d[2], d[3], d[4], d[5]);
            printf("GetDHAllParam a   %f %f %f %f %f %f\n", a[0], a[1], a[2], a[3], a[4], a[5]);
            printf("GetDHAllParam alpha   %f %f %f %f %f %f\n", alpha[0], alpha[1], alpha[2], alpha[3], alpha[4], alpha[5]);
            printf("GetDHAllParam beta   %f %f %f %f %f %f\n", beta[0], beta[1], beta[2], beta[3], beta[4], beta[5]);
            printf("GetDHAllParam theta   %f %f %f %f %f %f\n", theta[0], theta[1], theta[2], theta[3], theta[4], theta[5]);
        }
        robot.Sleep(1000);
        robot.CloseRPC();
        robot.Sleep(1000);
        return 0;
    }