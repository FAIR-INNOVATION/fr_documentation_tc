機器人狀態查詢
===============

.. toctree:: 
    :maxdepth: 5

獲取當前關節位置(角度)
++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetActualJointPosDegree(flag=1)``"
    "描述", "獲取關節當前位置(角度)"
    "必選參數", "無"
    "默認參數", "- ``flag``：0-阻塞，1-非阻塞，默認1"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``joint_pos=[j1,j2,j3,j4,j5,j6]``：當前關節位置(角度)"

獲取當前關節位置(弧度)
+++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetActualJointPosRadian(flag=1)``"
    "描述", "獲取關節當前位置(弧度)"
    "必選參數", "無"
    "默認參數", "- ``flag``：0-阻塞，1-非阻塞 默認1"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``joint_pos=[j1,j2,j3,j4,j5,j6]``：當前關節位置(弧度)"

獲取關節反饋速度-deg/s
+++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetActualJointSpeedsDegree(flag=1)``"
    "描述", "獲取關節反饋速度-deg/s"
    "必選參數", "無"
    "默認參數", "- ``flag``：0-阻塞，1-非阻塞 默認1"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``speed=[j1,j2,j3,j4,j5,j6]``：關節反饋速度-deg/s"

獲取關節反饋加速度-deg/s^2
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetActualJointAccDegree(flag=1)``"
    "描述", "獲取關節反饋加速度-deg/s^2"
    "必選參數", "無"
    "默認參數", "- ``flag``：0-阻塞，1-非阻塞 默認1"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``acc=[j1,j2,j3,j4,j5,j6]``：關節反饋加速度-deg/s^2"

獲取TCP指令合速度
+++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetTargetTCPCompositeSpeed(flag=1)``"
    "描述", "獲取TCP指令合速度"
    "必選參數", "無"
    "默認參數", "- ``flag``：0-阻塞，1-非阻塞 默認1"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``[tcp_speed,ori_speed]``：tcp_speed-線性合速度 ori_speed-姿態合速度"

獲取TCP反饋合速度
+++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetActualTCPCompositeSpeed(flag=1)``"
    "描述", "獲取TCP反饋合速度"
    "必選參數", "無"
    "默認參數", "- ``flag``：0-阻塞，1-非阻塞 默認1"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``[tcp_speed,ori_speed]``：tcp_speed-線性合速度 ori_speed-姿態合速度"

獲取TCP指令速度
+++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetTargetTCPSpeed(flag=1)``"
    "描述", "獲取TCP指令速度"
    "必選參數", "無"
    "默認參數", "- ``flag``：0-阻塞，1-非阻塞 默認1"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``speed=[x,y,z,rx,ry,rz]``：TCP指令速度，mm/s"

獲取TCP反饋速度
+++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetActualTCPSpeed(flag=1)``"
    "描述", "獲取TCP反饋速度"
    "必選參數", "無"
    "默認參數", "- ``flag``：0-阻塞，1-非阻塞 默認1"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``speed=[x,y,z,rx,ry,rz]``：TCP反饋速度"

獲取當前工具位姿
++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetActualTCPPose(flag=1)``"
    "描述", "獲取當前工具位姿"
    "必選參數", "無"
    "默認參數", "- ``flag``：0-阻塞，1-非阻塞 默認1"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``tcp_pose=[x,y,z,rx,ry,rz]``：當前工具位姿"

獲取當前工具座標系編號
+++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetActualTCPNum(flag=1)``"
    "描述", "獲取當前工具座標系編號"
    "必選參數", "無"
    "默認參數", "- ``flag``：0-阻塞，1-非阻塞 默認1"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``tool_id``:工具座標系編號"

獲取當前工件座標系編號
+++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetActualWObjNum(flag=1)``"
    "描述", "獲取當前工件座標系編號"
    "必選參數", "無"
    "默認參數", "- ``flag``：0-阻塞，1-非阻塞  默認1"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``wobj_id``:工件座標系編號"

獲取當前末端法蘭位姿
++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetActualToolFlangePose(flag=1)``"
    "描述", "獲取當前末端法蘭位姿"
    "必選參數", "無"
    "默認參數", "- ``flag``：0-阻塞，1-非阻塞  默認1"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``flange_pose=[x,y,z,rx,ry,rz]``：當前末端法蘭位姿"

獲取當前關節轉矩
+++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetJointTorques(flag=1)``"
    "描述", "獲取當前關節轉矩"
    "必選參數", "無"
    "默認參數", "``flag``：0-阻塞，1-非阻塞  默認1"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``torques=[j1,j2,j3,j4,j5,j6]``：關節扭矩"

獲取系統時間
++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetSystemClock()``"
    "描述", "獲取系統時間"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``t_ms``: 系統時間，單位 [ms]"

同步系統時間至機器人
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetRobottime(self)``"
    "描述", "獲取目前上位機系統時間並發送給機器人，同步系統時間（由於QNX系統限制，同步精度為分鐘級）"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode"

同步系統時間至機器人代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    import time
    from datetime import datetime, timedelta


    def main():
        # 與機器人控制器建立連線
        robot = Robot.RPC('192.168.58.2')
        time.sleep(0.5)

        print("========== Set and Get Robot Time Test ==========")

        # 設定前獲取系統時鐘
        ret, t_ms = robot.GetSystemClock()
        if ret == 0 and t_ms is not None:
            print(f"system clock : {t_ms}")
            # 機器人儲存UTC+8，轉換回PC時間（減8小時）
            robot_time = datetime.fromtimestamp(t_ms / 1000.0) - timedelta(hours=8)
            print(f"BEFORE Robot Time: {robot_time.strftime('%Y-%m-%d %H:%M:%S')}")
        else:
            print(f"GetSystemClock failed, ret:{ret}")

        # 設定機器人時間為PC時間
        ret = robot.SetRobottime()
        print(f"SetRobottime ret: {ret}")

        # 設定後獲取機器人時間
        ret, t_ms_after = robot.GetSystemClock()
        if ret == 0 and t_ms_after is not None:
            print(f"system clock : {t_ms_after}")
            # 機器人儲存UTC+8，轉換回PC時間（減8小時）
            robot_time = datetime.fromtimestamp(t_ms_after / 1000.0) - timedelta(hours=8)

            # PC時間 - 顯示系統當地時間
            pc_time = datetime.now()

            # 將兩者時間截斷至分鐘
            pc_minute = pc_time.replace(second=0, microsecond=0)
            robot_minute = robot_time.replace(second=0, microsecond=0)

            # 比較一致性
            is_consistent = (pc_minute == robot_minute)
            if is_consistent:
                print(f"Consistent     | PC time: {pc_minute.strftime('%Y-%m-%d %H:%M')}  | Robot time: {robot_minute.strftime('%Y-%m-%d %H:%M')}")
            else:
                print(f"Inconsistent | PC time: {pc_minute.strftime('%Y-%m-%d %H:%M')}  | Robot time: {robot_minute.strftime('%Y-%m-%d %H:%M')}")
        else:
            print(f"GetSystemClock failed, ret:{ret}")

        # 關閉連線
        robot.CloseRPC()


    if __name__ == "__main__":
        main()

查詢機器人運動是否完成
++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetRobotMotionDone()``"
    "描述", "查詢機器人運動是否完成"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``state``: 機器人運動狀態，0-未完成，1-完成"

查詢機器人運動隊列緩存長度
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetMotionQueueLength()``"
    "描述", "查詢機器人運動隊列緩存長度"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``len``：緩存長度"

獲取機器人急停狀態
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetRobotEmergencyStopState()``"
    "描述", "獲取機器人急停狀態"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``state``：急停狀態，0-非急停，1-急停"

獲取SDK與機器人的通訊狀態
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetSDKComState()``"
    "描述", "獲取SDK與機器人的通訊狀態"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``state``：通訊狀態，0-通訊正常，1-通訊異常"

獲取安全停止信號
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetSafetyStopState()``"
    "描述", "獲取安全停止信號"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``[si0_state,si1_state]``：si0_state 安全停止信號SI0，0-無效，1-有效 si1_state 安全停止信號SI1，0-無效，1-有效"

獲取關節驅動器當前溫度(℃)
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetJointDriverTemperature()``"
    "描述", "獲取關節驅動器當前溫度(℃)"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``data=[t1,t2,t3,t4,t5,t6]``：各關節當前溫度"

獲取關節驅動器當前扭矩(Nm)
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetJointDriverTorque()``"
    "描述", "獲取關節驅動器當前扭矩(Nm)"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``data=[j1,j2,j3,j4,j5,j6]``：關節扭矩 [fx,fy,fz,tx,ty,tz]"

獲取機器人狀態
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetRobotRealTimeState()``"
    "描述", "獲取機器人狀態"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``robot_state_pkg``：機器人狀態結構體"

機器人狀態查詢代碼示例
++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')
    error,[yangle, zangle] = robot.GetRobotInstallAngle()
    print(f"yangle:{yangle},zangle:{zangle}")
    error,j_deg = robot.GetActualJointPosDegree(0)
    print(f"joint pos deg:{j_deg[0]},{j_deg[1]},{j_deg[2]},{j_deg[3]},{j_deg[4]},{j_deg[5]}")
    error,jointSpeed = robot.GetActualJointSpeedsDegree(0)
    print(f"joint speeds deg:{jointSpeed[0]},{jointSpeed[1]},{jointSpeed[2]},{jointSpeed[3]},{jointSpeed[4]},{jointSpeed[5]}")
    error,jointAcc = robot.GetActualJointAccDegree(0)
    print(f"joint acc deg:{jointAcc[0]},{jointAcc[1]},{jointAcc[2]},{jointAcc[3]},{jointAcc[4]},{jointAcc[5]}")
    error,[tcp_speed, ori_speed] = robot.GetTargetTCPCompositeSpeed(0)
    print(f"GetTargetTCPCompositeSpeed tcp {tcp_speed}; ori {ori_speed}")
    error,[tcp_speed, ori_speed] = robot.GetActualTCPCompositeSpeed(0)
    print(f"GetActualTCPCompositeSpeed tcp {tcp_speed}; ori {ori_speed}")
    error,targetSpeed = robot.GetTargetTCPSpeed(0)
    print(f"GetTargetTCPSpeed {targetSpeed[0]},{targetSpeed[1]},{targetSpeed[2]},{targetSpeed[3]},{targetSpeed[4]},{targetSpeed[5]}")
    error,actualSpeed = robot.GetActualTCPSpeed(0)
    print(f"GetActualTCPSpeed {actualSpeed[0]},{actualSpeed[1]},{actualSpeed[2]},{actualSpeed[3]},{actualSpeed[4]},{actualSpeed[5]}")
    error,tcp = robot.GetActualTCPPose(0)
    print(f"tcp pose:{tcp[0]},{tcp[1]},{tcp[2]},{tcp[3]},{tcp[4]},{tcp[5]}")
    error,flange = robot.GetActualToolFlangePose(0)
    print(f"flange pose:{flange[0]},{flange[1]},{flange[2]},{flange[3]},{flange[4]},{flange[5]}")
    error,id = robot.GetActualTCPNum(0)
    print(f"tcp num:{id}")
    error,id = robot.GetActualWObjNum(0)
    print(f"wobj num:{id}")
    error,jtorque = robot.GetJointTorques(0)
    print(f"torques:{jtorque[0]},{jtorque[1]},{jtorque[2]},{jtorque[3]},{jtorque[4]},{jtorque[5]}")
    error,t_ms = robot.GetSystemClock()
    print(f"system clock:{t_ms}")
    error,config = robot.GetRobotCurJointsConfig()
    print(f"joint config:{config}")
    error,motionDone = robot.GetRobotMotionDone()
    print(f"GetRobotMotionDone:{motionDone}")
    error,len = robot.GetMotionQueueLength()
    print(f"GetMotionQueueLength:{len}")
    error,emergState = robot.GetRobotEmergencyStopState()
    print(f"GetRobotEmergencyStopState:{emergState}")
    error,comstate = robot.GetSDKComState()
    print(f"GetSDKComState:{comstate}")
    error,[si0_state, si1_state] = robot.GetSafetyStopState()
    print(f"GetSafetyStopState:{si0_state} {si1_state}")
    error,temp = robot.GetJointDriverTemperature()
    print(f"Temperature:{temp[0]},{temp[1]},{temp[2]},{temp[3]},{temp[4]},{temp[5]}")
    error,torque = robot.GetJointDriverTorque()
    print(f"torque:{torque[0]},{torque[1]},{torque[2]},{torque[3]},{torque[4]},{torque[5]}")
    error,pkg = robot.GetRobotRealTimeState()
    robot.CloseRPC()

逆運動學求解
++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetInverseKin(type,desc_pos,config=-1)``"
    "描述", "逆運動學，笛卡爾位姿求解關節位置 "
    "必選參數", "- ``type``:0-絕對位姿(基座標系)，1-相對位姿（基座標系），2-相對位姿（工具座標系）
    - ``desc_pose``:[x,y,z,rx,ry,rz],工具位姿，單位[mm][°]"
    "默認參數", "- ``config``:關節配置，[-1]-參考當前關節位置求解，[0~7]-依據關節配置求解 默認-1"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``joint_pos=[j1,j2,j3,j4,j5,j6]``：逆運動學解，笛卡爾位姿求解關節位置"

逆運動學求解-指定參考位置
++++++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetInverseKinRef(type,desc_pos,joint_pos_ref)``"
    "描述", "逆運動學，工具位姿求解關節位置，參考指定關節位置求解"
    "必選參數", "- ``type``:0-絕對位姿(基座標系)，1-相對位姿（基座標系），2-相對位姿（工具座標系）
    - ``desc_pos``：[x,y,z,rx,ry,rz]工具位姿，單位[mm][°]
    - ``joint_pos_ref``：[j1,j2,j3,j4,j5,j6]，關節參考位置，單位[°]"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``joint_pos=[j1,j2,j3,j4,j5,j6]``：逆運動學解，工具位姿求解關節位置"

逆運動學求解，笛卡爾空間包含擴展軸位置
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetInverseKinExaxis(type, desc_pos, exaxis, tool, workPiece, config = -1)``"
    "描述", "逆運動學求解，笛卡爾空間包含擴展軸位置"
    "必選參數", "- ``type``: 0-絕對位姿(基座標系)，1-增量位姿(基座標系)，2-增量位姿(工具座標系)
    - ``desc_pos``: 笛卡爾位姿
    - ``exaxis``: 擴展軸位置
    - ``tool``: 工具號
    - ``workPiece``: 工件號
    - ``config -1``: 自動求解，0-7對應八組解"
    "預設參數", "無"
    "返回值", "- 錯誤碼 成功-0 失敗- errcode
    - ``joint_pos``：關節位置"

逆運動學求解包含擴展軸位置程式碼範例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    import time
    robot = Robot.RPC('192.168.58.2')
    desc = [99.957, -0.002, 29.994, -176.569, -6.757, -167.462]
    exaxis = [100.0, 0.0, 0.0, 0.0]
    jointPos = [0.0] * 6
    offsetPos = [0.0] * 6
    rtn,pkg = robot.GetRobotRealTimeState()
    toolnum = pkg.tool
    workPcsNum = pkg.user
    rtn, jointPos = robot.GetInverseKinExaxis(0, desc, exaxis, toolnum, workPcsNum)
    print(f"GetInverseKinExaxis joint is {jointPos[0]},{jointPos[1]},{jointPos[2]},{jointPos[3]},{jointPos[4]},{jointPos[5]}")
    robot.ExtAxisMove(exaxis, 100, -1)
    robot.MoveJ(joint_pos=jointPos, desc_pos=desc, tool=toolnum, user=workPcsNum, vel=100.0, acc=100.0, ovl=100.0, exaxis_pos=exaxis, blendT=-1, offset_flag=0, offset_pos=offsetPos)
    robot.CloseRPC()
    return 0

逆運動學求解-是否有解
++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetInverseKinHasSolution(type,desc_pos,joint_pos_ref)``"
    "描述", "逆運動學，工具位姿求解關節位置 是否有解"
    "必選參數", "- ``type``:0-絕對位姿(基座標系)，1-相對位姿（基座標系），2-相對位姿（工具座標系）
    - ``desc_pos``：[x,y,z,rx,ry,rz]工具位姿，單位[mm][°]
    - ``joint_pos_ref``：[j1,j2,j3,j4,j5,j6]，關節參考位置，單位[°]"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``result``:“True”-有解，“False”-無解"

取得機器人8組逆解
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``TCFToAllJoint(self, tcp_pose, tool, workpiece, exPos)``"
    "描述", "取得8組逆解"
    "必選參數", "
    - ``tcp_pose``: 笛卡爾位姿，6個元素[x,y,z,rx,ry,rz]
    - ``tool``: 工具座標系
    - ``workpiece``: 工件座標系
    - ``exPos``: 擴展軸位置，4個元素
    "
    "預設參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``jPos``：輸出8組關節角度，二維列表，每組6個關節值，共48個值"

取得機器人8組逆解程式碼範例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    import time

    def main():
        # Establish connection with the robot controller
        robot = Robot.RPC('192.168.58.2')
        time.sleep(0.5)  # Wait for connection and data reception

        # Get current TCP pose
        ret, curTcp = robot.GetActualTCPPose(1)
        if ret != 0:
            print(f"GetActualTCPPose failed, ret:{ret}")
            robot.CloseRPC()
            return

        print(f"Current TCP pose: x={curTcp[0]:.3f}, y={curTcp[1]:.3f}, z={curTcp[2]:.3f}, "
            f"a={curTcp[3]:.3f}, b={curTcp[4]:.3f}, c={curTcp[5]:.3f}")

        # Exaxis position, all zeros here
        exPos = [0.0, 0.0, 0.0, 0.0]

        # Call TCFToAllJoint to get 8 inverse solutions, tool=0, workpiece=0
        rtn, allJoints = robot.TCFToAllJoint(curTcp, 0, 0, exPos)
        if rtn != 0:
            print(f"TCFToAllJoint failed, rtn:{rtn}")
            robot.CloseRPC()
            return

        # Verify each solution with forward kinematics
        for i in range(8):
            joint = allJoints[i]

            print(f"JOINT{i + 1}: j1={joint[0]:.3f}, j2={joint[1]:.3f}, j3={joint[2]:.3f}, "
                f"j4={joint[3]:.3f}, j5={joint[4]:.3f}, j6={joint[5]:.3f}")

            # Forward kinematics to get cartesian pose of the i-th solution
            rtn, pos = robot.GetForwardKin(joint)
            if rtn != 0:
                # Skip this solution if forward kinematics fails
                continue

            print(f"POS{i + 1}: x={pos[0]:.3f}, y={pos[1]:.3f}, z={pos[2]:.3f}, "
                f"a={pos[3]:.3f}, b={pos[4]:.3f}, c={pos[5]:.3f}")

        # Close connection
        robot.CloseRPC()

    if __name__ == "__main__":
        main()

正運動學求解
+++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetForwardKin(joint_pos)``"
    "描述", "正運動學，關節位置求解工具位姿"
    "必選參數", "- ``joint_pos``:[j1,j2,j3,j4,j5,j6]:關節位置，單位[°]"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``desc_pos=[x,y,z,rx,ry,rz]``：正運動學解，關節位置求解工具位姿"

機器人正逆運動學計算代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')
    j1 = [-11.904, -99.669, 117.473, -108.616, -91.726, 74.256]
    desc_pos1 = [-419.524, -13.000, 351.569, -178.118, 0.314, 3.833]
    error, inverseRtn = robot.GetInverseKin(0, desc_pos=desc_pos1, config=-1)
    print(f"dcs1 GetInverseKin rtn is {inverseRtn[0]}, {inverseRtn[1]}, {inverseRtn[2]}, "
          f"{inverseRtn[3]}, {inverseRtn[4]}, {inverseRtn[5]}")
    error, inverseRtn = robot.GetInverseKinRef(0, desc_pos=desc_pos1, joint_pos_ref=j1)
    print(f"dcs1 GetInverseKinRef rtn is {inverseRtn[0]}, {inverseRtn[1]}, {inverseRtn[2]}, "
          f"{inverseRtn[3]}, {inverseRtn[4]}, {inverseRtn[5]}")
    error, hasResult = robot.GetInverseKinHasSolution(0, desc_pos=desc_pos1, joint_pos_ref=j1)
    print(f"dcs1 GetInverseKinRef result {hasResult}")
    error, forwordResult = robot.GetForwardKin(j1)
    print(f"jpos1 forwordResult rtn is {forwordResult[0]}, {forwordResult[1]}, {forwordResult[2]}, "
          f"{forwordResult[3]}, {forwordResult[4]}, {forwordResult[5]}")
    robot.CloseRPC()

查詢機器人示教管理點位數據
++++++++++++++++++++++++++
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetRobotTeachingPoint(name)``"
    "描述", "查詢機器人示教管理點位數據"
    "必選參數", "``name``：點位名"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``[x,y,z,rx,ry,rz,j1,j2,j3,j4,j5,j6,tool,wobj,speed,acc,e1,e2,e3,e4]``：點位數據"

獲取DH補償參數
++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.1

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetDHCompensation()``"
    "描述", "獲取DH補償參數"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``dhCompensation=[cmpstD1,cmpstA2,cmpstA3,cmpstD4,cmpstD5,cmpstD6]``：機器人DH參數補償值(mm)"

獲取控制箱SN碼
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.1

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetRobotSN()``"
    "描述", "獲取控制箱SN碼"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``SNCode``：控制箱SN碼"

查詢機器人示教管理點位數據代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')
    name = "P1"
    rtn, data = robot.GetRobotTeachingPoint(name)
    print(f"{rtn} name is: {name}")
    for i in range(20):
        print(f"data is: {data[i]}")
    rtn,que_len = robot.GetMotionQueueLength()
    print(f"GetMotionQueueLength rtn is: {rtn}, queue length is: {que_len}")
    retval,dh = robot.GetDHCompensation()
    print(f"retval is: {retval}")
    print(f"dh is: {dh[0]} {dh[1]} {dh[2]} {dh[3]} {dh[4]} {dh[5]}")
    error,sn = robot.GetRobotSN()
    print(f"robot SN is {sn[0]}")
    robot.CloseRPC()

根據編號獲取工具座標系
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionchanged:: python SDK-V3.9.8

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetToolCoordWithID(id)``"
    "描述", "根據編號獲取工具座標系"
    "必選參數", "- ``id``：工具座標系編號"
    "默認參數", "無"
    "返回值", "
    - 錯誤碼 成功-0  失敗- errcode
    - ``coord``：座標系數值
    - ``type``：工具類型 (可選) 0-工具；1-感測器
    - ``install``：安裝位置 (可選) 0-機器人末端；1-機器人外部
    - ``toolID``：工具ID
    - ``loadNo``：負載編號
    "

根據編號獲取工件座標系
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionchanged:: python SDK-V3.9.8

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetWObjCoordWithID(id)``"
    "描述", "根據編號獲取工件座標系"
    "必選參數", "- ``id``：工件座標系編號"
    "默認參數", "無"
    "返回值", "
    - 錯誤碼 成功-0  失敗- errcode
    - ``coord``：座標系數值
    - ``refFrame``：參考座標系
    "

根據編號獲取外部工具座標系
+++++++++++++++++++++++++++++++++++++++++++++
.. versionchanged:: python SDK-V3.9.8

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetExToolCoordWithID(id)``"
    "描述", "根據編號獲取外部工具座標系"
    "必選參數", "- ``id``：外部工具座標系編號"
    "默認參數", "無"
    "返回值", "
    - 錯誤碼 成功-0  失敗- errcode
    - ``coord``：座標系數值
    - ``tcoord``：機器人末端安裝工件座標系位姿 (6個值: [x, y, z, rx, ry, rz])
    "

根據編號獲取擴展軸座標系
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.6

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetExAxisCoordWithID(id)``"
    "描述", "根據編號獲取擴展軸座標系"
    "必選參數", "- ``id``：擴展軸座標系編號"
    "默認參數", "無"
    "返回值", "
    - 錯誤碼 成功-0  失敗- errcode
    - ``coord``：座標系數值
    - ``axisCoordNum``：擴展軸號 (可選) bit0-bit3對應擴展軸1-擴展軸4；如值為3,對應應用擴展軸[1,2]
    - ``calibFlag``：標定標誌 (可選) 0-未標定；1-已標定
    "

根據編號獲取負載質量及質心
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.6

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetTargetPayloadWithID(id)``"
    "描述", "根據編號獲取負載質量及質心"
    "必選參數", "- ``id``：擴展軸座標系編號"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``weight``：負載質量
    - ``cog``：負載質心"

獲取當前工具座標系
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.6

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetCurToolCoord()``"
    "描述", "獲取當前工具座標系"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``coord``：座標系數值"

獲取當前工件座標系
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.6

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetCurWObjCoord()``"
    "描述", "獲取當前工件座標系"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``coord``：座標系數值"

獲取當前外部工具座標系
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.6

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetCurExToolCoord()``"
    "描述", "獲取當前外部工具座標系"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``coord``：座標系數值"

獲取當前擴展軸座標系
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.6

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetCurExAxisCoord()``"
    "描述", "獲取當前擴展軸座標系"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``coord``：座標系數值"

獲取機器人座標系及負載代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    import time

    def main():
        robot = Robot.RPC('192.168.58.2')
        time.sleep(0.5)  

        time.sleep(2)

        id = 1
        rtn, toolCoord, type_val, install, toolID, loadNo = robot.GetToolCoordWithID(id)
        print(f"GetToolCoordWithID {id}, {toolCoord[0]:.6f} {toolCoord[1]:.6f} {toolCoord[2]:.6f} {toolCoord[3]:.6f} {toolCoord[4]:.6f} {toolCoord[5]:.6f},  type = {type_val}, install = {install}, toolID = {toolID}, loadNo = {loadNo}")
        rtn, wobjCoord, refFrame = robot.GetWObjCoordWithID(id)
        print(f"GetWObjCoordWithID {id}, {wobjCoord[0]:.6f} {wobjCoord[1]:.6f} {wobjCoord[2]:.6f} {wobjCoord[3]:.6f} {wobjCoord[4]:.6f} {wobjCoord[5]:.6f}, refFrame = {refFrame}")
        rtn, extoolCoord, exworkpieceCoord = robot.GetExToolCoordWithID(21)
        print(f"GetExToolCoordWithID {id}, {extoolCoord[0]:.6f} {extoolCoord[1]:.6f} {extoolCoord[2]:.6f} {extoolCoord[3]:.6f} {extoolCoord[4]:.6f} {extoolCoord[5]:.6f}, {exworkpieceCoord[0]:.6f} {exworkpieceCoord[1]:.6f} {exworkpieceCoord[2]:.6f} {exworkpieceCoord[3]:.6f} {exworkpieceCoord[4]:.6f} {exworkpieceCoord[5]:.6f}")
        rtn, exAxisCoord, axisCoordNum, calibFlag = robot.GetExAxisCoordWithID(id)
        print(f"GetExAxisCoordWithID {id}, {exAxisCoord[0]:.6f} {exAxisCoord[1]:.6f} {exAxisCoord[2]:.6f} {exAxisCoord[3]:.6f} {exAxisCoord[4]:.6f} {exAxisCoord[5]:.6f}, axisCoordNum = {axisCoordNum}, calibFlag = {calibFlag}")
        rtn, weight, cog = robot.GetTargetPayloadWithID(id)
        print(f"GetTargetPayloadWithID {id}, {weight:.6f} {cog[0]:.6f} {cog[1]:.6f} {cog[2]:.6f}")
        rtn, toolCoord = robot.GetCurToolCoord()
        print(f"GetCurToolCoord {toolCoord[0]:.6f} {toolCoord[1]:.6f} {toolCoord[2]:.6f} {toolCoord[3]:.6f} {toolCoord[4]:.6f} {toolCoord[5]:.6f}")
        rtn, wobjCoord = robot.GetCurWObjCoord()
        print(f"GetCurWObjCoord {wobjCoord[0]:.6f} {wobjCoord[1]:.6f} {wobjCoord[2]:.6f} {wobjCoord[3]:.6f} {wobjCoord[4]:.6f} {wobjCoord[5]:.6f}")
        rtn, extoolCoord = robot.GetCurExToolCoord()
        print(f"GetCurExToolCoord {extoolCoord[0]:.6f} {extoolCoord[1]:.6f} {extoolCoord[2]:.6f} {extoolCoord[3]:.6f} {extoolCoord[4]:.6f} {extoolCoord[5]:.6f}")

        rtn, exAxisCoord = robot.GetCurExAxisCoord()
        print(f"GetCurExAxisCoord {exAxisCoord[0]:.6f} {exAxisCoord[1]:.6f} {exAxisCoord[2]:.6f} {exAxisCoord[3]:.6f} {exAxisCoord[4]:.6f} {exAxisCoord[5]:.6f}")
        rtn, weightT = robot.GetTargetPayload(0)
        rtn, cogT = robot.GetTargetPayloadCog(0)
        print(f"GetTargetPayload {weightT:.6f} {cogT[0]:.6f} {cogT[1]:.6f} {cogT[2]:.6f}")
        coordSet = [0.0, 1.0, 2.0, 3.0, 4.0, 5.0]

        rtn = robot.SetToolCoord(1, coordSet, 0, 0, 1, 0)
        print(f"SetToolCoord rtn is {rtn}")

        rtn = robot.SetWObjCoord(1, coordSet, 0)
        print(f"SetWObjCoord rtn is {rtn}")

        rtn = robot.SetLoadWeight(1, 1.3)
        print(f"SetLoadWeight rtn is {rtn}")

        rtn = robot.SetLoadCoord(10.0, 20.0, 30.0,1)
        print(f"SetLoadCoord rtn is {rtn}")

        etcp = [0.0, 0.0, 100.0, 0.0, 0.0, 0.0]
        etool = [0.0, 0.0, 50.0, 0.0, 0.0, 0.0]
        rtn = robot.SetExToolCoord(21, etcp, etool)
        print(f"SetExToolCoord rtn is {rtn}")

        rtn = robot.ExtAxisActiveECoordSys(1, 1, coordSet, 1)
        print(f"ExtAxisActiveECoordSys rtn is {rtn}")

        robot.CloseRPC()

    if __name__ == "__main__":
        main()

獲取機器人DH補償模型
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetDHCompenMode(self)``"
    "描述", "獲取機器人DH補償模型"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``mode``： 0-DH1.0；1-DH2.0"

獲取機器人DH2.0參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetDHAllParam(self)``"
    "描述", "獲取機器人DH2.0參數"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``d``：連桿偏距(mm)
    - ``a``：連桿長度(mm)
    - ``alpha``：連桿扭角(°)
    - ``beta``：連桿偏角(°)
    - ``theta``：關節零位(°)
    "

獲取機器人DH補償模型及DH2.0參數代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: python
    :linenos:

    from fairino import Robot
    import time

    def main():
        # Establish connection with the robot controller
        robot = Robot.RPC('192.168.58.2')
        time.sleep(0.5)  # Wait for connection and data reception

        print("========== Get Robot DH Param Test ==========")

        # Get DH compensation mode
        rtn, compenMode = robot.GetDHCompenMode()
        print(f"GetDHCompenMode {compenMode}")

        if compenMode == 0:
            # Mode 0: get DH compensation values
            retval, dh = robot.GetDHCompensation()
            print(f"retval is: {retval}")
            print(f"dh is: {dh[0]} {dh[1]} {dh[2]} {dh[3]} {dh[4]} {dh[5]}")

        elif compenMode == 1:
            # Mode 1: get all DH parameters
            rtn, d, a, alpha, beta, theta = robot.GetDHAllParam()
            print(f"GetDHAllParam d   {d[0]} {d[1]} {d[2]} {d[3]} {d[4]} {d[5]}")
            print(f"GetDHAllParam a   {a[0]} {a[1]} {a[2]} {a[3]} {a[4]} {a[5]}")
            print(f"GetDHAllParam alpha   {alpha[0]} {alpha[1]} {alpha[2]} {alpha[3]} {alpha[4]} {alpha[5]}")
            print(f"GetDHAllParam beta   {beta[0]} {beta[1]} {beta[2]} {beta[3]} {beta[4]} {beta[5]}")
            print(f"GetDHAllParam theta   {theta[0]} {theta[1]} {theta[2]} {theta[3]} {theta[4]} {theta[5]}")

        time.sleep(1)

        # Close connection
        robot.CloseRPC()
        time.sleep(1)


    if __name__ == "__main__":
        main()