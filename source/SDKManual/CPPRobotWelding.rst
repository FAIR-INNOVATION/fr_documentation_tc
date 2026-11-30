機器人焊接
======================

.. toctree:: 
    :maxdepth: 5

設置焊接工藝曲線參數
+++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 設置焊接工藝曲線參數
     * @param [in] id 焊接工藝編號(1-99)
     * @param [in] startCurrent 起弧電流(A)
     * @param [in] startVoltage 起弧電壓(V)
     * @param [in] startTime 起弧時間(ms)
     * @param [in] weldCurrent 焊接電流(A)
     * @param [in] weldVoltage 焊接電壓(V)
     * @param [in] endCurrent 收弧電流(A)
     * @param [in] endVoltage 收弧電壓(V)
     * @param [in] endTime 收弧時間(ms)
     * @return 錯誤碼
     */
    errno_t WeldingSetProcessParam(int id, double startCurrent, double startVoltage, double startTime, double weldCurrent, double weldVoltage, double endCurrent, double endVoltage, double endTime);

獲取焊接工藝曲線參數
+++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 獲取焊接工藝曲線參數
     * @param [in] id 焊接工藝編號(1-99)
     * @param [out] startCurrent 起弧電流(A)
     * @param [out] startVoltage 起弧電壓(V)
     * @param [out] startTime 起弧時間(ms)
     * @param [out] weldCurrent 焊接電流(A)
     * @param [out] weldVoltage 焊接電壓(V)
     * @param [out] endCurrent 收弧電流(A)
     * @param [out] endVoltage 收弧電壓(V)
     * @param [out] endTime 收弧時間(ms)
     * @return 錯誤碼
     */
    errno_t WeldingGetProcessParam(int id, double& startCurrent, double& startVoltage, double& startTime, double& weldCurrent, double& weldVoltage, double& endCurrent, double& endVoltage, double& endTime);

設置焊接電流與輸出模擬量對應關係
+++++++++++++++++++++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 設置焊接電流與輸出模擬量對應關係
    * @param [in] currentMin 焊接電流-模擬量輸出線性關係左側點電流值(A)
    * @param [in] currentMax 焊接電流-模擬量輸出線性關係右側點電流值(A)
    * @param [in] outputVoltageMin 焊接電流-模擬量輸出線性關係左側點模擬量輸出電壓值(V)
    * @param [in] outputVoltageMax 焊接電流-模擬量輸出線性關係右側點模擬量輸出電壓值(V)
    * @return 錯誤碼
    */
    errno_t WeldingSetCurrentRelation(double currentMin, double currentMax, double outputVoltageMin, double outputVoltageMax);

設置焊接電壓與輸出模擬量對應關係
+++++++++++++++++++++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 設置焊接電壓與輸出模擬量對應關係
    * @param [in] weldVoltageMin 焊接電壓-模擬量輸出線性關係左側點焊接電壓值(A)
    * @param [in] weldVoltageMax 焊接電壓-模擬量輸出線性關係右側點焊接電壓值(A)
    * @param [in] outputVoltageMin 焊接電壓-模擬量輸出線性關係左側點模擬量輸出電壓值(V)
    * @param [in] outputVoltageMax 焊接電壓-模擬量輸出線性關係右側點模擬量輸出電壓值(V)
    * @return 錯誤碼
    */
    errno_t WeldingSetVoltageRelation(double weldVoltageMin, double weldVoltageMax, double outputVoltageMin, double outputVoltageMax);

獲取焊接電流與輸出模擬量對應關係
+++++++++++++++++++++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取焊接電流與輸出模擬量對應關係
    * @param [out] currentMin 焊接電流-模擬量輸出線性關係左側點電流值(A)
    * @param [out] currentMax 焊接電流-模擬量輸出線性關係右側點電流值(A)
    * @param [out] outputVoltageMin 焊接電流-模擬量輸出線性關係左側點模擬量輸出電壓值(V)
    * @param [out] outputVoltageMax 焊接電流-模擬量輸出線性關係右側點模擬量輸出電壓值(V)
    * @return 錯誤碼
    */
    errno_t WeldingGetCurrentRelation(double *currentMin, double *currentMax, double *outputVoltageMin, double *outputVoltageMax);

獲取焊接電壓與輸出模擬量對應關係
+++++++++++++++++++++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取焊接電壓與輸出模擬量對應關係
    * @param [out] weldVoltageMin 焊接電壓-模擬量輸出線性關係左側點焊接電壓值(A)
    * @param [out] weldVoltageMax 焊接電壓-模擬量輸出線性關係右側點焊接電壓值(A)
    * @param [out] outputVoltageMin 焊接電壓-模擬量輸出線性關係左側點模擬量輸出電壓值(V)
    * @param [out] outputVoltageMax 焊接電壓-模擬量輸出線性關係右側點模擬量輸出電壓值(V)
    * @return 錯誤碼
    */
    errno_t WeldingGetVoltageRelation(double *weldVoltageMin, double *weldVoltageMax, double *outputVoltageMin, double *outputVoltageMax);

設置焊接電流
+++++++++++++++++++++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 設置焊接電流
    * @param [in] ioType 控制IO類型 0-控制箱IO；1-擴展IO
    * @param [in] current 焊接電流值(A)
    * @param [in] AOIndex 焊接電流控制箱模擬量輸出端口(0-1)
    * @param [in] blend 是否平滑 0-不平滑；1-平滑
    * @return 錯誤碼
    */
    errno_t WeldingSetCurrent(int ioType, double current, int AOIndex, int blend);

設置焊接電壓
+++++++++++++++++++++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 設置焊接電壓
    * @param [in] ioType 控制IO類型 0-控制箱IO；1-擴展IO
    * @param [in] voltage 焊接電壓值(V)
    * @param [in] AOIndex 焊接電壓控制箱模擬量輸出端口(0-1)
    * @param [in] blend 是否平滑 0-不平滑；1-平滑
    * @return 錯誤碼
    */
    errno_t WeldingSetVoltage(int ioType, double voltage, int AOIndex, int blend);

設置擺動參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c++
    :linenos:

    /**
    * @brief 設置擺動參數
    * @param [in] weaveNum 擺焊參數配置編號[0-7]
    * @param [in] weaveType 擺動類型 0-三角波擺動(LIN/ARC/Circle)；1-垂直L型三角波擺動(LIN/ARC/Circle)；2-圓形擺動-順時針(LIN)；3-圓形擺動-逆時針(LIN)；4-正弦波擺動(LIN/ARC/Circle)；5-垂直L型正弦波擺動(LIN/ARC/Circle)；6-立焊三角擺動[0-9]
    * @param [in] weaveFrequency 擺動頻率(Hz)[>0]
    * @param [in] weaveIncStayTime 擺動等待時間 0-週期不包含等待時間；1-週期包含等待時間[0-1]
    * @param [in] weaveRange 擺動幅度(mm)[>0]
    * @param [in] weaveLeftRange 垂直三角擺動左側邊長度(mm)[>=0]
    * @param [in] weaveRightRange 垂直三角擺動右側邊長度(mm)[>=]
    * @param [in] additionalStayTime 垂直三角擺動零點停留時間(mm)[>=0]
    * @param [in] weaveLeftStayTime 擺動左停留時間(ms)[>=0]
    * @param [in] weaveRightStayTime 擺動右停留時間(ms)[>=0]
    * @param [in] weaveCircleRadio 圓形擺動-回調比例(0-100%)
    * @param [in] weaveStationary 擺動位置等待，0-等待時間內位置繼續移動；1-等待時間內位置靜止[0-1]
    * @param [in] weaveYawAngle 擺動方向方位角(繞擺動Z軸旋轉)，單位°[-180-180]
    * @param [in] weaveRotAngle 擺動方向側傾角(繞擺動X軸偏轉)，單位°[-180-180]
    * @param [in] weavePendulumLength 搖槍擺動的擺長，單位mm 
    * @param [in] weavePendulumAngle 搖槍擺動的擺角，單位°
    * @return 錯誤碼
    */
    errno_t WeaveSetPara(int weaveNum, int weaveType, double weaveFrequency, int weaveIncStayTime, double weaveRange, double weaveLeftRange, double weaveRightRange, int additionalStayTime, int weaveLeftStayTime,  int weaveRightStayTime, int weaveCircleRadio, int weaveStationary, double weaveYawAngle,  double weaveRotAngle = 0, double weavePendulumLength = 0, double weavePendulumAngle = 0);

搖槍擺動參數設置代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c++
    :linenos:

    int TestWeaveWithSwing()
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
        JointPos j1(-72.561, -38.933, 92.047, -143.101, -90.000, 17.439);
        JointPos j2(-100.211, -44.358, 105.565, -151.192, -90.007, -10.211);
        DescPose desc_pos1(-300.008, 599.999, -199.999, -0.013, -0.004, 0.000);
        DescPose desc_pos2(-0.004, 599.977, -200.038, -0.017, -0.004, 0.000);
        DescPose offset_pos(0, 0, 0, 0, 0, 0);
        ExaxisPos epos(0, 0, 0, 0);
        int tool = 1;
        int user = 0;
        float vel = 100.0;
        float acc = 100.0;
        float ovl = 100.0;
        float oacc = 100.0;
        float blendT = -1.0;
        float blendR = -1.0;
        uint8_t flag = 0;
        uint8_t search = 0;
        int blendMode = 0;
        int velAccMode = 0;
        robot.SetSpeed(5);
        rtn = robot.WeaveSetPara(0, 10, 1.000000, 0, 2.000000, 0.000000, 0.000000, 0, 50, 80, 0, 1, 0.000000, 0.000000, 20, 15);
        cout << "rtn is: " << rtn << endl;
        rtn = robot.MoveJ(&j1, &desc_pos1, tool, user, vel, acc, ovl, &epos, blendT, flag, &offset_pos);
        printf("movej errcode:%d\n", rtn);
        robot.WeaveStart(0);
        rtn = robot.MoveL(&j2, &desc_pos2, tool, user, vel, acc, ovl, blendR, blendMode, &epos, search, flag, &offset_pos, oacc, velAccMode);
        printf("movel errcode:%d\n", rtn);
        robot.WeaveEnd(0);
        robot.Sleep(1000);
        robot.CloseRPC();
        robot.Sleep(1000);
        return 0;
    }

設置焊接參數代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    int TestSetWeldParam(void)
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
        robot.WeldingSetProcessParam(1, 177, 27, 1000, 178, 28, 176, 26, 1000);
        robot.WeldingSetProcessParam(2, 188, 28, 555, 199, 29, 133, 23, 333);
        double startCurrent = 0;
        double startVoltage = 0;
        double startTime = 0;
        double weldCurrent = 0;
        double weldVoltage = 0;
        double endCurrent = 0;
        double endVoltage = 0;
        double endTime = 0;
        robot.WeldingGetProcessParam(1, startCurrent, startVoltage, startTime, weldCurrent, weldVoltage, endCurrent, endVoltage, endTime);
        cout << "the Num 1 process param is " << startCurrent << " " << startVoltage << " " << startTime << " " << weldCurrent << " " << weldVoltage << " " << endCurrent << " " << endVoltage << " " << endTime << endl;
        robot.WeldingGetProcessParam(2, startCurrent, startVoltage, startTime, weldCurrent, weldVoltage, endCurrent, endVoltage, endTime);
        cout << "the Num 2 process param is " << startCurrent << " " << startVoltage << " " << startTime << " " << weldCurrent << " " << weldVoltage << " " << endCurrent << " " << endVoltage << " " << endTime << endl;
        rtn = robot.WeldingSetCurrentRelation(0, 400, 0, 10, 0);
        cout << "WeldingSetCurrentRelation rtn is: " << rtn << endl;
        rtn = robot.WeldingSetVoltageRelation(0, 40, 0, 10, 1);
        cout << "WeldingSetVoltageRelation rtn is: " << rtn << endl;
        double current_min = 0;
        double current_max = 0;
        double vol_min = 0;
        double vol_max = 0;
        double output_vmin = 0;
        double output_vmax = 0;
        int curIndex = 0;
        int volIndex = 0;
        rtn = robot.WeldingGetCurrentRelation(&current_min, &current_max, &output_vmin, &output_vmax, &curIndex);
        cout << "WeldingGetCurrentRelation rtn is: " << rtn << endl;
        cout << "current min " << current_min << " current max " << current_max << " output vol min " << output_vmin << " output vol max " << output_vmax << endl;
        rtn = robot.WeldingGetVoltageRelation(&vol_min, &vol_max, &output_vmin, &output_vmax, &volIndex);
        cout << "WeldingGetVoltageRelation rtn is: " << rtn << endl;
        cout << "vol min " << vol_min << " vol max " << vol_max << " output vol min " << output_vmin << " output vol max " << output_vmax << endl;
        rtn = robot.WeldingSetCurrent(0, 100, 0, 0);
        cout << "WeldingSetCurrent rtn is: " << rtn << endl;
        this_thread::sleep_for(chrono::seconds(3));
        rtn = robot.WeldingSetVoltage(0, 10, 0, 0);
        cout << "WeldingSetVoltage rtn is: " << rtn << endl;
        rtn = robot.WeaveSetPara(0, 0, 2.000000, 0, 10.000000, 0.000000, 0.000000, 0, 0, 0, 0, 0, 60.000000);
        cout << "rtn is: " << rtn << endl;
        robot.WeaveOnlineSetPara(0, 0, 1, 0, 20, 0, 0, 0, 0);
        rtn = robot.WeldingSetCheckArcInterruptionParam(1, 200);
        printf("WeldingSetCheckArcInterruptionParam  %d\n", rtn);
        rtn = robot.WeldingSetReWeldAfterBreakOffParam(1, 5.7, 98.2, 0);
        printf("WeldingSetReWeldAfterBreakOffParam  %d\n", rtn);
        int enable = 0;
        double length = 0;
        double velocity = 0;
        int moveType = 0;
        int checkEnable = 0;
        int arcInterruptTimeLength = 0;
        rtn = robot.WeldingGetCheckArcInterruptionParam(&checkEnable, &arcInterruptTimeLength);
        printf("WeldingGetCheckArcInterruptionParam checkEnable %d  arcInterruptTimeLength %d\n", checkEnable, arcInterruptTimeLength);
        rtn = robot.WeldingGetReWeldAfterBreakOffParam(&enable, &length, &velocity, &moveType);
        printf("WeldingGetReWeldAfterBreakOffParam enable = %d, length = %lf, velocity = %lf, moveType = %d\n", enable, length, velocity, moveType);
        robot.SetWeldMachineCtrlModeExtDoNum(17);
        for (int i = 0; i < 5; i++)
        {
            int getCtrlMode = -1;
            robot.SetWeldMachineCtrlMode(0);
            robot.GetWeldMachineCtrlMode(getCtrlMode);
            printf("GetWeldMachineCtrlMode %d\n", getCtrlMode);
            robot.Sleep(1000);
            robot.SetWeldMachineCtrlMode(1);
            robot.GetWeldMachineCtrlMode(getCtrlMode);
            printf("GetWeldMachineCtrlMode %d\n", getCtrlMode);
            robot.Sleep(1000);
        }
        robot.CloseRPC();
        return 0;
    }

即時設置擺動參數
+++++++++++++++++++++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 即時設置擺動參數
    * @param [in] weaveNum 擺焊參數配置編號
    * @param [in] weaveType 擺動類型 0-平面三角波擺動；1-垂直L型三角波擺動；2-順時針圓形擺動；3-逆時針圓形擺動；4-平面正弦波擺動；5-垂直L型正弦波擺動；6-垂直三角波擺動；7-垂直正弦波擺動
    * @param [in] weaveFrequency 擺動頻率(Hz)
    * @param [in] weaveIncStayTime 等待模式 0-週期不包含等待時間；1-週期包含等待時間
    * @param [in] weaveRange 擺動幅度(mm)
    * @param [in] weaveLeftStayTime 擺動左停留時間(ms)
    * @param [in] weaveRightStayTime 擺動右停留時間(ms)
    * @param [in] weaveCircleRadio 圓形擺動-回調比率(0-100%)
    * @param [in] weaveStationary 擺動位置等待，0-等待時間內位置繼續移動；1-等待時間內位置靜止
    * @return 錯誤碼
    */
    errno_t WeaveOnlineSetPara(int weaveNum, int weaveType, double weaveFrequency, int weaveIncStayTime, double weaveRange, int weaveLeftStayTime, int weaveRightStayTime, int weaveCircleRadio, int weaveStationary);

設置機器人焊接電弧意外中斷檢測參數
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.8-3.7.8

.. code-block:: c++
    :linenos:

    /**
	 * @brief 設置機器人焊接電弧意外中斷檢測參數
	 * @param [in] checkEnable 是否使能檢測；0-不使能；1-使能
	 * @param [in] arcInterruptTimeLength 電弧中斷確認時長(ms)
	 * @return 錯誤碼
    */
	errno_t WeldingSetCheckArcInterruptionParam(int checkEnable, int arcInterruptTimeLength);

獲取機器人焊接電弧意外中斷檢測參數
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.8-3.7.8

.. code-block:: c++
    :linenos:

    /**
	 * @brief 獲取機器人焊接電弧意外中斷檢測參數
	 * @param [out] checkEnable 是否使能檢測；0-不使能；1-使能
	 * @param [out] arcInterruptTimeLength 電弧中斷確認時長(ms)
	 * @return 錯誤碼
    */
	errno_t WeldingGetCheckArcInterruptionParam(int* checkEnable, int* arcInterruptTimeLength);

設置機器人焊接中斷恢復參數
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.8-3.7.8

.. code-block:: c++
    :linenos:

    /**
	 * @brief 設置機器人焊接中斷恢復參數
	 * @param [in] enable 是否使能焊接中斷恢復
	 * @param [in] length 焊縫重疊距離(mm)
	 * @param [in] velocity 機器人回到再起弧點速度百分比(0-100)
	 * @param [in] moveType 機器人運動到再起弧點方式；0-LIN；1-PTP
	 * @return 錯誤碼
    */
	errno_t WeldingSetReWeldAfterBreakOffParam(int enable, double length, double velocity, int moveType);
    
獲取機器人焊接中斷恢復參數
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.8-3.7.8

.. code-block:: c++
    :linenos:

    /**
	 * @brief 獲取機器人焊接中斷恢復參數
	 * @param [out] enable 是否使能焊接中斷恢復
	 * @param [out] length 焊縫重疊距離(mm)
	 * @param [out] velocity 機器人回到再起弧點速度百分比(0-100)
	 * @param [out] moveType 機器人運動到再起弧點方式；0-LIN；1-PTP
	 * @return 錯誤碼
    */
	errno_t WeldingGetReWeldAfterBreakOffParam(int* enable, double* length, double* velocity, int* moveType);

設置焊機控制模式擴展DO端口
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置焊機控制模式擴展DO端口
    * @param DONum 焊機控制模式DO端口(0-127)
    * @return 錯誤碼
    */
    errno_t SetWeldMachineCtrlModeExtDoNum(int DONum);

設置焊機控制模式
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置焊機控制模式
    * @param [in] mode 焊機控制模式;0-直流一元模式；1-脈衝一元模式；2-JOB模式；3-近控模式；4-分別模式；5-CC/CV模式；6-TIG；7-CMT; 8-松下-有脈衝模式，9-松下-無脈衝模式
    * @param [in] ioType 控制類型；0-控制箱IO;1-數字通信協議(UDP);2-數字通信協議(ModbusTCP)
    * @return 錯誤碼
    */
    errno_t SetWeldMachineCtrlMode(int mode, int ioType = 1);

獲取焊機控制模式
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-V3.9.8
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取焊機控制模式
    * @param [out] mode 焊機控制模式;0-直流一元模式；1-脈衝一元模式；2-JOB模式；3-近控模式；4-分別模式；5-CC/CV模式；6-TIG；7-CMT
    * @return 錯誤碼
    */
    errno_t GetWeldMachineCtrlMode(int& mode);    

焊接開始
++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 焊接開始
    * @param [in] ioType io類型 0-控制器IO； 1-擴展IO
    * @param [in] arcNum 焊機配置文件編號
    * @param [in] timeout 起弧超時時間
    * @return 錯誤碼
    */
    errno_t ARCStart(int ioType, int arcNum, int timeout);

焊接結束
++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 焊接結束
    * @param [in] ioType io類型 0-控制器IO； 1-擴展IO
    * @param [in] arcNum 焊機配置文件編號
    * @param [in] timeout 熄弧超時時間
    * @return 錯誤碼
    */
    errno_t ARCEnd(int ioType, int arcNum, int timeout);

擺動開始
+++++++++++++++++++++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 擺動開始
    * @param [in] weaveNum 擺焊參數配置編號
    * @return 錯誤碼
    */
    errno_t WeaveStart(int weaveNum);

擺動結束
+++++++++++++++++++++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 擺動結束
    * @param [in] weaveNum 擺焊參數配置編號
    * @return 錯誤碼
    */
    errno_t WeaveEnd(int weaveNum);

正向送絲
+++++++++++++++++++++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 正向送絲
    * @param [in] ioType io類型  0-控制器IO；1-擴展IO
    * @param [in] wireFeed 送絲控制  0-停止送絲；1-送絲
    * @return 錯誤碼
    */
    errno_t SetForwardWireFeed(int ioType, int wireFeed);

反向送絲
+++++++++++++++++++++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 反向送絲
    * @param [in] ioType io類型  0-控制器IO；1-擴展IO
    * @param [in] wireFeed 送絲控制  0-停止送絲；1-送絲
    * @return 錯誤碼
    */
    errno_t SetReverseWireFeed(int ioType, int wireFeed);

送氣
+++++++++++++++++++++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 送氣
    * @param [in] ioType io類型  0-控制器IO；1-擴展IO
    * @param [in] airControl 送氣控制  0-停止送氣；1-送氣
    * @return 錯誤碼
    */
    errno_t SetAspirated(int ioType, int airControl);

設置機器人焊接中斷後恢復焊接
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.8-3.7.8

.. code-block:: c++
    :linenos:

    /**
	 * @brief 設置機器人焊接中斷後恢復焊接
	 * @return 錯誤碼
    */
	errno_t WeldingStartReWeldAfterBreakOff();

設置機器人焊接中斷後退出焊接
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.8-3.7.8

.. code-block:: c++
    :linenos:

    /**
	 * @brief 設置機器人焊接中斷後退出焊接
	 * @return 錯誤碼
	 */
	errno_t WeldingAbortWeldAfterBreakOff();

機器人焊接控制代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c++
    :linenos:

    int TestWelding(void)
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
      robot.SetForwardWireFeed(0, 1);
      robot.Sleep(1000);
      robot.SetForwardWireFeed(0, 0);
      robot.SetReverseWireFeed(0, 1);
      robot.Sleep(1000);
      robot.SetReverseWireFeed(0, 0);
      robot.SetAspirated(0, 1);
      robot.Sleep(1000);
      robot.SetAspirated(0, 0);
      robot.WeldingSetCurrent(1, 230, 0, 0);
      robot.WeldingSetVoltage(1, 24, 0, 1);
      DescPose p1Desc(228.879, -503.594, 453.984, -175.580, 8.293, 171.267);
      JointPos p1Joint(102.700, -85.333, 90.518, -102.365, -83.932, 22.134);
      DescPose p2Desc(-333.302, -435.580, 449.866, -174.997, 2.017, 109.815);
      JointPos p2Joint(41.862, -85.333, 90.526, -100.587, -90.014, 22.135);
      ExaxisPos exaxisPos(0, 0, 0, 0);
      DescPose offdese(0, 0, 0, 0, 0, 0);
      robot.MoveJ(&p1Joint, &p1Desc, 13, 0, 20, 100, 100, &exaxisPos, -1, 0, &offdese);
      robot.ARCStart(1, 0, 10000);
      robot.WeaveStart(0);
      robot.MoveL(&p2Joint, &p2Desc, 13, 0, 20, 100, 100, -1, 0, &exaxisPos, 0, 0, &offdese);
      robot.ARCEnd(1, 0, 10000);
      robot.WeaveEnd(0);
      robot.WeldingStartReWeldAfterBreakOff();
      robot.WeldingAbortWeldAfterBreakOff();
      robot.CloseRPC();
      return 0;
    }


段焊開始
+++++++++++++++++++++++++++++++++++++++++++++

.. versionadded:: C++SDK-v2.1.1.0

.. code-block:: c++
    :linenos:

    /**
    * @brief 段焊開始
    * @param [in] startDesePos 起始點笛卡爾位置
    * @param [in] endDesePos 結束點笛卡爾位姿
    * @param [in] startJPos 起始點關節位姿
    * @param [in] endJPos 結束點關節位姿
    * @param [in] weldLength 焊接段長度(mm)
    * @param [in] noWeldLength 非焊接段長度(mm)
    * @param [in] weldIOType 焊接IO類型(0-控制箱IO；1-擴展IO)
    * @param [in] arcNum 焊機配置文件編號
    * @param [in] weldTimeout 起/收弧超時時間
    * @param [in] isWeave 是否擺動
    * @param [in] weaveNum 擺焊參數配置編號
    * @param [in] tool 工具座標號，範圍[0~14]
    * @param [in] user 工件座標號，範圍[0~14]
    * @param [in] vel 速度百分比，範圍[0~100]
    * @param [in] acc 加速度百分比，範圍[0~100],暫不開放
    * @param [in] ovl 速度縮放因子，範圍[0~100]
    * @param [in] blendR [-1.0]-運動到位(阻塞)，[0~1000.0]-平滑半徑(非阻塞)，單位mm
    * @param [in] epos 擴展軸位置，單位mm
    * @param [in] search 0-不焊絲尋位，1-焊絲尋位
    * @param [in] offset_flag 0-不偏移，1-基座標系/工件座標系下偏移，2-工具座標系下偏移
    * @param [in] offset_pos 位姿偏移量
    * @return 錯誤碼
    */
    errno_t SegmentWeldStart(DescPose *startDesePos, DescPose *endDesePos, JointPos *startJPos, JointPos *endJPos, double weldLength, double noWeldLength, int weldIOType, int arcNum, int weldTimeout, bool isWeave, int weaveNum, int tool, int user, float vel, float acc, float ovl, float blendR, ExaxisPos *epos, uint8_t search, uint8_t offset_flag, DescPose *offset_pos);

機器人段焊代碼示例
+++++++++++++++++++++++++++++++++++++++++++++
.. versionchanged:: C++SDK-v2.1.2.0

.. code-block:: c++
    :linenos:

    int TestSegWeld(void)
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
      robot.WeldingSetCurrent(1, 230, 0, 0);
      robot.WeldingSetVoltage(1, 24, 0, 1);
      DescPose p1Desc(228.879, -503.594, 453.984, -175.580, 8.293, 171.267);
      JointPos p1Joint(102.700, -85.333, 90.518, -102.365, -83.932, 22.134);
      DescPose p2Desc(-333.302, -435.580, 449.866, -174.997, 2.017, 109.815);
      JointPos p2Joint(41.862, -85.333, 90.526, -100.587, -90.014, 22.135);
      ExaxisPos exaxisPos(0, 0, 0, 0);
      DescPose offdese(0, 0, 0, 0, 0, 0);
      rtn = robot.SegmentWeldStart(&p1Desc, &p2Desc, &p1Joint, &p2Joint, 20, 20, 0, 0, 5000, 0, 0, 0, 0, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese);
      printf("SegmentWeldStart rtn is %d\n", rtn);
      robot.CloseRPC();
      return 0;
    }


仿真擺動開始
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 仿真擺動開始
     * @param [in] weaveNum 擺動參數編號
     * @return 錯誤碼
     */
    errno_t WeaveStartSim(int weaveNum);

仿真擺動結束
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 仿真擺動結束
     * @param [in] weaveNum 擺動參數編號
     * @return 錯誤碼
     */
    errno_t WeaveEndSim(int weaveNum);

開始軌跡檢測預警(不運動)
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 開始軌跡檢測預警(不運動)
     * @param [in] weaveNum  擺動參數編號
     * @return 錯誤碼
     */
    errno_t WeaveInspectStart(int weaveNum);

結束軌跡檢測預警(不運動)
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 結束軌跡檢測預警(不運動)
     * @param [in] weaveNum  擺動參數編號
     * @return 錯誤碼
     */
    errno_t WeaveInspectEnd(int weaveNum);

擺動漸變開始
+++++++++++++++++++++++++

.. code-block:: c++
    :linenos:

    /**
     * @brief 擺動漸變開始
     * @param [in] weaveChangeFlag 1-變擺動參數；2-變擺動參數+焊接速度
     * @param [in] weaveNum 擺動編號 
     * @param [in] velStart 焊接開始速度，(cm/min)
     * @param [in] velEnd 焊接結束速度，(cm/min)
     * @return 錯誤碼
     */
     errno_t WeaveChangeStart(int weaveChangeFlag, int weaveNum, double velStart, double velEnd);

機器人擺動漸變焊接代碼示例
+++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c++
    :linenos:
    
    int TestWeave(void)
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
      DescPose p1Desc(228.879, -503.594, 453.984, -175.580, 8.293, 171.267);
      JointPos p1Joint(102.700, -85.333, 90.518, -102.365, -83.932, 22.134);
      DescPose p2Desc(-333.302, -435.580, 449.866, -174.997, 2.017, 109.815);
      JointPos p2Joint(41.862, -85.333, 90.526, -100.587, -90.014, 22.135);
      ExaxisPos exaxisPos(0, 0, 0, 0);
      DescPose offdese(0, 0, 0, 0, 0, 0);
      robot.MoveJ(&p1Joint, &p1Desc, 13, 0, 20, 100, 100, &exaxisPos, -1, 0, &offdese);
      robot.WeaveStartSim(0);
      robot.MoveL(&p2Joint, &p2Desc, 13, 0, 20, 100, 100, -1, 0, &exaxisPos, 0, 0, &offdese);
      robot.WeaveEndSim(0);
      robot.MoveJ(&p1Joint, &p1Desc, 13, 0, 20, 100, 100, &exaxisPos, -1, 0, &offdese);
      robot.WeaveInspectStart(0);
      robot.MoveL(&p2Joint, &p2Desc, 13, 0, 20, 100, 100, -1, 0, &exaxisPos, 0, 0, &offdese);
      robot.WeaveInspectEnd(0);
      robot.WeldingSetVoltage(1, 19, 0, 0);
      robot.WeldingSetCurrent(1, 190, 0, 0);
      robot.MoveL(&p1Joint, &p1Desc, 1, 1, 100, 100, 50, -1, &exaxisPos, 0, 0, &offdese);
      robot.ARCStart(1, 0, 10000);
      robot.ArcWeldTraceControl(1, 0, 1, 0.06, 5, 5, 60, 1, 0.06, 5, 5, 80, 0, 0, 4, 1, 10, 0, 0);
      robot.WeaveStart(0);
      robot.WeaveChangeStart(1, 0, 50, 30);
      robot.MoveL(&p2Joint, &p2Desc, 1, 1, 100, 100, 1, -1, &exaxisPos, 0, 0, &offdese);
      robot.WeaveChangeEnd();
      robot.WeaveEnd(0);
      robot.ArcWeldTraceControl(0, 0, 1, 0.06, 5, 5, 60, 1, 0.06, 5, 5, 80, 0, 0, 4, 1, 10, 0, 0);
      robot.ARCEnd(1, 0, 10000);
      robot.CloseRPC();
      return 0;
    }

擺動漸變結束
+++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.2.0-3.8.0

.. code-block:: c++
    :linenos:

	/**
	 * @brief  擺動漸變結束
	 * @return  錯誤碼
	 */
    errno_t WeaveChangeEnd();

擴展IO-配置焊機氣體檢測信號
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 擴展IO-配置焊機氣體檢測信號
     * @param [in] DONum 氣體檢測信號擴展DO編號
     * @return 錯誤碼
     */
    errno_t SetAirControlExtDoNum(int DONum);

擴展IO-配置焊機起弧信號
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 擴展IO-配置焊機起弧信號
     * @param [in] DONum 焊機起弧信號擴展DO編號
     * @return 錯誤碼
     */
    errno_t SetArcStartExtDoNum(int DONum);

擴展IO-配置焊機反向送絲信號
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 擴展IO-配置焊機反向送絲信號
     * @param [in] DONum 反向送絲信號擴展DO編號
     * @return 錯誤碼
     */
    errno_t SetWireReverseFeedExtDoNum(int DONum);

擴展IO-配置焊機正向送絲信號
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 擴展IO-配置焊機正向送絲信號
     * @param [in] DONum 正向送絲信號擴展DO編號
     * @return 錯誤碼
     */
    errno_t SetWireForwardFeedExtDoNum(int DONum);

擴展IO-配置焊機起弧成功信號
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 擴展IO-配置焊機起弧成功信號
     * @param [in] DINum 起弧成功信號擴展DI編號
     * @return 錯誤碼
     */
    errno_t SetArcDoneExtDiNum(int DINum);

擴展IO-配置焊機準備信號
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 擴展IO-配置焊機準備信號
     * @param [in] DINum 焊機準備信號擴展DI編號
     * @return 錯誤碼
     */
    errno_t SetWeldReadyExtDiNum(int DINum);

擴展IO-配置焊接中斷恢復信號
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 擴展IO-配置焊接中斷恢復信號
     * @param [in] reWeldDINum 焊接中斷後恢復焊接信號擴展DI編號
     * @param [in] abortWeldDINum 焊接中斷後退出焊接信號擴展DI編號
     * @return 錯誤碼
     */
    errno_t SetExtDIWeldBreakOffRecover(int reWeldDINum, int abortWeldDINum);
    
獲取擴展DI功能配置
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-V3.9.8
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 獲取擴展DI功能配置
     * @param [out] DIConfig 擴展DI輸入配置；DIConfig[0]-焊機準備擴展DI端口；
                                         DIConfig[1]-起弧成功擴展DI端口；
                                            DIConfig[2]-焊接中斷恢復擴展DI端口；
                                            DIConfig[3]-焊接中斷退出擴展DI端口；
                                            DIConfig[4]-焊絲尋位成功擴展DI端口；
                                            DIConfig[5]-雷射焊機運行狀態擴展DI端口；
                                            DIConfig[6]-雷射焊機故障狀態擴展DI端口；
                                            DIConfig[7-15]-預留
    * @return  錯誤碼
    */
    errno_t GetExtDIConfig(int DIConfig[16]);
    
獲取擴展DO功能配置
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-V3.9.8
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 獲取擴展DO功能配置
     * @param [out] DOConfig 擴展DO輸入配置；DOConfig[0]-焊機起弧擴展DO端口；
                                            DOConfig[1]-氣體檢測擴展DO端口；
                                            DOConfig[2]-正向送絲擴展DO端口；
                                            DOConfig[3]-反向送絲擴展DO端口；
                                            DOConfig[4]-焊絲尋位擴展DO端口；
                                            DOConfig[5]-焊機控制模式擴展DO端口；
                                            DOConfig[6]-雷射焊機使能擴展DO端口；
                                            DOConfig[7]-雷射焊機啟動(出光)擴展DO端口；
                                            DOConfig[8]-雷射焊機復位擴展DO端口；
                                            DOConfig[9-15]-預留
    * @return  錯誤碼
    */
    errno_t GetExtDOConfig(int DOConfig[16]);    

設置擴展IO焊接信號代碼示例
+++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    int TestExtDIConfig(void)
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
        robot.SetArcStartExtDoNum(10);
        robot.SetAirControlExtDoNum(20);
        robot.SetWireForwardFeedExtDoNum(30);
        robot.SetWireReverseFeedExtDoNum(40);
        robot.SetWeldReadyExtDiNum(50);
        robot.SetArcDoneExtDiNum(60);
        robot.SetExtDIWeldBreakOffRecover(70, 80);
        robot.SetWireSearchExtDIONum(0, 1);
        int DIConfig[16] = { 0 };
        int DOConfig[16] = { 0 };
        rtn = robot.GetExtDIConfig(DIConfig);
        printf("GetExtDIConfig rtn is %d\n welder ready %d\narc done %d\nreweld start %d\nabort reweld %d\nwiresearch done %d\nLaser welding State %d\nlaser welding error state %d\n",
            rtn, DIConfig[0], DIConfig[1], DIConfig[2], DIConfig[3], DIConfig[4], DIConfig[5], DIConfig[6]);
        rtn = robot.GetExtDOConfig(DOConfig);
        printf("GetExtDOConfig rtn is %d\n Arc Start %d\nAir Test %d\nWire forward %d\nWire Inverse %d\nwiresearch %d\nWeld Mode %d\nlaser Enable %d\nLaser On %d\nLaser Reset Error %d\n",
            rtn, DOConfig[0], DOConfig[1], DOConfig[2], DOConfig[3], DOConfig[4], DOConfig[5], DOConfig[6], DOConfig[7], DOConfig[8]);
        robot.CloseRPC();
        return 0;
    }
    
電弧跟蹤控制
+++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

      /**
      * @brief  電弧跟蹤控制
   	  * @param  [in] flag 開關，0-關；1-開
  	  * @param  [in] dalayTime 滯後時間，單位ms
  	  * @param  [in] isLeftRight 左右偏差補償
  	  * @param  [in] klr 左右調節係數(靈敏度);
  	  * @param  [in] tStartLr 左右開始補償時間cyc
  	  * @param  [in] stepMaxLr 左右每次最大補償量 mm
  	  * @param  [in] sumMaxLr 左右總計最大補償量 mm
  	  * @param  [in] isUpLow 上下偏差補償
  	  * @param  [in] kud 上下調節係數(靈敏度);
  	  * @param  [in] tStartUd 上下開始補償時間cyc
  	  * @param  [in] stepMaxUd 上下每次最大補償量 mm
  	  * @param  [in] sumMaxUd 上下總計最大補償量
  	  * @param  [in] axisSelect 上下座標系選擇，0-擺動；1-工具；2-基座
  	  * @param  [in] referenceType 上下基準電流設定方式，0-反饋；1-常數
  	  * @param  [in] referSampleStartUd 上下基準電流採樣開始計數(反饋);，cyc
  	  * @param  [in] referSampleCountUd 上下基準電流採樣循環計數(反饋);，cyc
  	  * @param  [in] referenceCurrent 上下基準電流mA
  	  * @param  [in] offsetType 偏置跟蹤類型，0-不偏置；1-採樣；2-百分比
  	  * @param  [in] offsetParameter 偏置參數；採樣(偏置採樣開始時間，默認採一週期)；百分比(偏置百分比(-100 ~ 100))
  	  * @return  錯誤碼
  	  */
	 errno_t ArcWeldTraceControl(int flag, double delaytime, int isLeftRight, double klr, double tStartLr, double stepMaxLr, double sumMaxLr, int isUpLow, double kud, double tStartUd, double stepMaxUd, double sumMaxUd, int axisSelect, int referenceType, double referSampleStartUd, double referSampleCountUd, double referenceCurrent, int offsetType = 0, int offsetParameter = 0);

設置電弧跟蹤輸入信號端口
+++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

     /**
      * @brief  設置電弧跟蹤輸入信號端口
      * @param  [in] channel 電弧跟蹤AI通帶選擇,[0-3]
      * @return  錯誤碼
      */
     errno_t ArcWeldTraceExtAIChannelConfig(int channel);


電弧追蹤 + 多層多道補償開啓
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 電弧追蹤 + 多層多道補償開啓
    * @return 錯誤碼
    */
    errno_t ArcWeldTraceReplayStart();

電弧追蹤 + 多層多道補償關閉
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 電弧追蹤 + 多層多道補償關閉
    * @return 錯誤碼
    */
    errno_t ArcWeldTraceReplayEnd();

偏移量座標變化-多層多道焊
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 偏移量座標變化-多層多道焊
    * @return 錯誤碼
    */
    errno_t MultilayerOffsetTrsfToBase(DescTran pointO, DescTran pointX, DescTran pointZ, double dx, double dy, double db, DescPose& offset);

多層多道焊電弧跟蹤代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    int TestArcWeldTrace(void)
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
      JointPos mulitilineorigin1_joint(-24.090, -63.501, 84.288, -111.940, -93.426, 57.669);
      DescPose mulitilineorigin1_desc(-677.559, 190.951, -1.205, 1.144, -41.482, -82.577);
      DescTran mulitilineX1_desc;
      mulitilineX1_desc.x = -677.556;
      mulitilineX1_desc.y = 211.949;
      mulitilineX1_desc.z = -1.206;
      DescTran mulitilineZ1_desc;
      mulitilineZ1_desc.x = -677.564;
      mulitilineZ1_desc.y = 190.956;
      mulitilineZ1_desc.z = 19.817;
      JointPos mulitilinesafe_joint(-25.734, -63.778, 81.502, -108.975, -93.392, 56.021);
      DescPose mulitilinesafe_desc(-677.561, 211.950, 19.812, 1.144, -41.482, -82.577);
      JointPos mulitilineorigin2_joint(-29.743, -75.623, 101.241, -116.354, -94.928, 55.735);
      DescPose mulitilineorigin2_desc(-563.961, 215.359, -0.681, 2.845, -40.476, -87.443);
      DescTran mulitilineX2_desc;
      mulitilineX2_desc.x = -563.965;
      mulitilineX2_desc.y = 220.355;
      mulitilineX2_desc.z = -0.680;
      DescTran mulitilineZ2_desc;
      mulitilineZ2_desc.x = -563.968;
      mulitilineZ2_desc.y = 215.362;
      mulitilineZ2_desc.z = 4.331;
      ExaxisPos epos(0, 0, 0, 0);
      DescPose offset(0, 0, 0, 0, 0, 0);
      robot.Sleep(10);
      int error = robot.MoveJ(&mulitilinesafe_joint, &mulitilinesafe_desc, 13, 0, 10, 100, 100, &epos, -1, 0, &offset);
      printf("MoveJ return: %d\n", error);
      error = robot.MoveL(&mulitilineorigin1_joint, &mulitilineorigin1_desc, 13, 0, 10, 100, 100, -1, &epos, 0, 0, &offset, 0, 100);
      printf("MoveL return: %d\n", error);
      error = robot.MoveJ(&mulitilinesafe_joint, &mulitilinesafe_desc, 13, 0, 10, 100, 100, &epos, -1, 0, &offset);
      printf("MoveJ return: %d\n", error);
      error = robot.MoveL(&mulitilineorigin2_joint, &mulitilineorigin2_desc, 13, 0, 10, 100, 100, -1, &epos, 0, 0, &offset, 0, 100);
      printf("MoveL return: %d\n", error);
      error = robot.MoveJ(&mulitilinesafe_joint, &mulitilinesafe_desc, 13, 0, 10, 100, 100, &epos, -1, 0, &offset);
      printf("MoveJ return: %d\n", error);
      error = robot.MoveL(&mulitilineorigin1_joint, &mulitilineorigin1_desc, 13, 0, 10, 100, 100, -1, &epos, 0, 0, &offset, 0, 100);
      printf("MoveL return: %d\n", error);
      error = robot.ARCStart(1, 0, 3000);
      printf("ARCStart return: %d\n", error);
      error = robot.WeaveStart(0);
      printf("WeaveStart return: %d\n", error);
      error = robot.ArcWeldTraceControl(1, 0, 1, 0.06, 5, 5, 50, 1, 0.06, 5, 5, 55, 0, 0, 4, 1, 10);
      printf("ArcWeldTraceControl return: %d\n", error);
      error = robot.MoveL(&mulitilineorigin2_joint, &mulitilineorigin2_desc, 13, 0, 1, 100, 100, -1, &epos, 0, 0, &offset, 0, 100);
      printf("MoveL return: %d\n", error);
      error = robot.ArcWeldTraceControl(0, 0, 1, 0.06, 5, 5, 50, 1, 0.06, 5, 5, 55, 0, 0, 4, 1, 10);
      printf("ArcWeldTraceControl return: %d\n", error);
      error = robot.WeaveEnd(0);
      printf("WeaveEnd return: %d\n", error);
      error = robot.ARCEnd(1, 0, 10000);
      printf("ARCEnd return: %d\n", error);
      error = robot.MoveJ(&mulitilinesafe_joint, &mulitilinesafe_desc, 13, 0, 10, 100, 100, &epos, -1, 0, &offset);
      printf("MoveJ return: %d\n", error);
      error = robot.MultilayerOffsetTrsfToBase(mulitilineorigin1_desc.tran, mulitilineX1_desc, mulitilineZ1_desc, 10.0, 0.0, 0.0, offset);
      printf("MultilayerOffsetTrsfToBase return: %d offect is %f %f %f \n", error, offset.tran.x, offset.tran.y, offset.tran.z);
      error = robot.MoveL(&mulitilineorigin1_joint, &mulitilineorigin1_desc, 13, 0, 10, 100, 100, -1, &epos, 0, 1, &offset, 0, 100);
      printf("MoveL return: %d\n", error);
      error = robot.ARCStart(1, 0, 3000);
      printf("ARCStart return: %d\n", error);
      error = robot.MultilayerOffsetTrsfToBase(mulitilineorigin2_desc.tran, mulitilineX2_desc, mulitilineZ2_desc, 10, 0, 0, offset);
      printf("MultilayerOffsetTrsfToBase return: %d offect is %f %f %f \n", error, offset.tran.x, offset.tran.y, offset.tran.z);
      error = robot.ArcWeldTraceReplayStart();
      printf("ArcWeldTraceReplayStart return: %d\n", error);
      error = robot.MoveL(&mulitilineorigin2_joint, &mulitilineorigin2_desc, 13, 0, 2, 100, 100, -1, &epos, 0, 1, &offset, 0, 100);
      printf("MoveL return: %d\n", error);
      error = robot.ArcWeldTraceReplayEnd();
      printf("ArcWeldTraceReplayEnd return: %d\n", error);
      error = robot.ARCEnd(1, 0, 10000);
      printf("ARCEnd return: %d\n", error);
      error = robot.MoveJ(&mulitilinesafe_joint, &mulitilinesafe_desc, 13, 0, 10, 100, 100, &epos, -1, 0, &offset);
      printf("MoveJ return: %d\n", error);
      error = robot.MultilayerOffsetTrsfToBase(mulitilineorigin1_desc.tran, mulitilineX1_desc, mulitilineZ1_desc, 0, 10, 0, offset);
      printf("MultilayerOffsetTrsfToBase return: %d offect is %f %f %f \n", error, offset.tran.x, offset.tran.y, offset.tran.z);
      error = robot.MoveL(&mulitilineorigin1_joint, &mulitilineorigin1_desc, 13, 0, 10, 100, 100, -1, &epos, 0, 1, &offset, 0, 100);
      printf("MoveL return: %d\n", error);
      error = robot.ARCStart(1, 0, 3000);
      printf("ARCStart return: %d\n", error);
      error = robot.MultilayerOffsetTrsfToBase(mulitilineorigin2_desc.tran, mulitilineX2_desc, mulitilineZ2_desc, 0, 10, 0, offset);
      printf("MultilayerOffsetTrsfToBase return: %d offect is %f %f %f \n", error, offset.tran.x, offset.tran.y, offset.tran.z);
      error = robot.ArcWeldTraceReplayStart();
      printf("MoveJ return: %d\n", error);
      error = robot.MoveL(&mulitilineorigin2_joint, &mulitilineorigin2_desc, 13, 0, 2, 100, 100, -1, &epos, 0, 1, &offset, 0, 100);
      printf("MoveL return: %d\n", error);
      error = robot.ArcWeldTraceReplayEnd();
      printf("ArcWeldTraceReplayEnd return: %d\n", error);
      error = robot.ARCEnd(1, 0, 3000);
      printf("ARCEnd return: %d\n", error);
      error = robot.MoveJ(&mulitilinesafe_joint, &mulitilinesafe_desc, 13, 0, 10, 100, 100, &epos, -1, 0, &offset);
      printf("MoveJ return: %d\n", error);
      robot.CloseRPC();
      return 0;
    }

電弧跟蹤焊機電流反饋AI通道選擇
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
     * @brief 電弧跟蹤焊機電流反饋AI通道選擇
     * @param [in]  channel 通道；0-擴展AI0；1-擴展AI1；2-擴展AI2；3-擴展AI3；4-控制箱AI0；5-控制箱AI1
     * @return 錯誤碼
     */
     errno_t ArcWeldTraceAIChannelCurrent(int channel);

電弧跟蹤焊機電壓反饋AI通道選擇
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    /**
     * @brief 電弧跟蹤焊機電壓反饋AI通道選擇
     * @param [in]  channel 通道；0-擴展AI0；1-擴展AI1；2-擴展AI2；3-擴展AI3；4-控制箱AI0；5-控制箱AI1
     * @return 錯誤碼
     */
     errno_t ArcWeldTraceAIChannelVoltage(int channel);

電弧跟蹤焊機電流反饋轉換參數
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

     /**
      * @brief 電弧跟蹤焊機電流反饋轉換參數
      * @param [in] AILow AI通道下限，默認值0V，範圍[0-10V]
      * @param [in] AIHigh AI通道上限，默認值10V，範圍[0-10V]
      * @param [in] currentLow AI通道下限對應焊機電流值，默認值0V，範圍[0-200V]
      * @param [in] currentHigh AI通道上限對應焊機電流值，默認值100V，範圍[0-200V]
      * @return 錯誤碼
      */
     errno_t ArcWeldTraceCurrentPara(float AILow, float AIHigh, float currentLow, float currentHigh);

電弧跟蹤焊機電壓反饋轉換參數
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

     /**
    * @brief 電弧跟蹤焊機電壓反饋轉換參數
    * @param [in] AILow AI通道下限，默認值0V，範圍[0-10V]
    * @param [in] AIHigh AI通道上限，默認值10V，範圍[0-10V]
    * @param [in] voltageLow AI通道下限對應焊機電壓值，默認值0V，範圍[0-200V]
    * @param [in] voltageHigh AI通道上限對應焊機電壓值，默認值100V，範圍[0-200V]
    * @return 錯誤碼
    */
    errno_t ArcWeldTraceVoltagePara(float AILow, float AIHigh, float voltageLow, float voltageHigh);

電弧跟蹤代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c++
    :linenos:

    int WeldTraceControlWithCtrlBoxAI(FRRobot* robot)
    {
      DescPose startdescPose = { -473.86, 257.879, -20.849, -37.317, -42.021, 2.543 };
      JointPos startjointPos = { -43.487, -76.526, 95.568, -104.445, -89.356, 3.72 };

      DescPose enddescPose = { -499.844, 141.225, 7.72, -34.856, -40.17, 13.13 };
      JointPos endjointPos = { -31.305, -82.998, 99.401, -104.426, -89.35, 3.696 };

      DescPose safedescPose = { -504.043, 275.181, 40.908, -28.002, -42.025, -14.044 };
      JointPos safejointPos = { -39.078, -76.732, 87.227, -99.47, -94.301, 18.714 };

      ExaxisPos exaxisPos = { 0, 0, 0, 0 };
      DescPose offdese = { 0, 0, 0, 0, 0, 0 };

      robot->WeldingSetCurrentRelation(0, 495, 1, 10, 0);
      robot->WeldingSetVoltageRelation(10, 45, 1, 10, 1);

      robot->WeldingSetVoltage(0, 25, 1, 0);// ----設置電壓
      robot->WeldingSetCurrent(0, 260, 0, 0);// ----設置電流

      int rtn = robot->ArcWeldTraceAIChannelCurrent(4);
      cout << "ArcWeldTraceAIChannelCurrent rtn is " << rtn << endl;
      rtn = robot->ArcWeldTraceAIChannelVoltage(5);
      cout << "ArcWeldTraceAIChannelVoltage rtn is " << rtn << endl;
      rtn = robot->ArcWeldTraceCurrentPara(0, 5, 0, 500);
      cout << "ArcWeldTraceCurrentPara rtn is " << rtn << endl;
      rtn = robot->ArcWeldTraceVoltagePara(1.018, 10, 0, 50);
      cout << "ArcWeldTraceVoltagePara rtn is " << rtn << endl;
      robot->MoveJ(&safejointPos, &safedescPose, 1, 0, 5, 100, 100, &exaxisPos, -1, 0, &offdese);
      robot->MoveJ(&startjointPos, &startdescPose, 1, 0, 5, 100, 100, &exaxisPos, -1, 0, &offdese);
      rtn = robot->ArcWeldTraceControl(1, 0, 1, 0.08, 5, 5, 300, 1, 0.06, 4, 4, 300, 1, 0, 4, 1, 10, 0, 0);
      cout << "ArcWeldTraceControl rtn is " << rtn << endl;
      robot->ARCStart(0, 0, 10000);
      robot->WeaveStart(0);
      robot->MoveL(&endjointPos, &enddescPose, 1, 0, 100, 100, 2, -1, &exaxisPos, 0, 0, &offdese);
      robot->ARCEnd(0, 0, 10000);
      robot->WeaveEnd(0);
      robot->ArcWeldTraceControl(0, 0, 1, 0.08, 5, 5, 300, 1, 0.06, 4, 4, 300, 1, 0, 4, 1, 10, 0, 0);
      return 0;
    }

設置焊絲尋位擴展IO端口
++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置焊絲尋位擴展IO端口
    * @param searchDoneDINum 焊絲尋位成功DO端口(0-127)
    * @param searchStartDONum 焊絲尋位啓停控制DO端口(0-127)
    * @return 錯誤碼
    */
    errno_t SetWireSearchExtDIONum(int searchDoneDINum, int searchStartDONum);

示例程序
+++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    void TestUDPWireSearch(FRRobot* robot)
    {
    robot->ExtDevSetUDPComParam("192.168.58.88", 2021, 2, 50, 5, 50, 1, 50, 10);
    robot->ExtDevLoadUDPDriver();

    robot->SetWireSearchExtDIONum(0, 0);

    int rtn0, rtn1, rtn2 = 0;
    ExaxisPos exaxisPos = { 0.0, 0.0, 0.0, 0.0 };
    DescPose offdese = { 0.0, 0.0, 0.0, 0.0, 0.0, 0.0 };
    
    DescPose descStart = { -158.767, -510.596, 271.709, -179.427, -0.745, -137.349 };
    JointPos jointStart = { 61.667, -79.848, 108.639, -119.682, -89.700, -70.985 };
    
    DescPose descEnd = { 0.332, -516.427, 270.688, 178.165, 0.017, -119.989 };
    JointPos jointEnd = { 79.021, -81.839, 110.752, -118.298, -91.729, -70.981 };

    robot->MoveL(&jointStart, &descStart, 1, 0, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese);
    robot->MoveL(&jointEnd, &descEnd, 1, 0, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese);
    
    DescPose descREF0A = { -66.106, -560.746, 270.381, 176.479, -0.126, -126.745 };
    JointPos jointREF0A = { 73.531, -75.588, 102.941, -116.250, -93.347, -69.689 };
    
    DescPose descREF0B = { -66.109, -528.440, 270.407, 176.479, -0.129, -126.744 };
    JointPos jointREF0B = { 72.534, -79.625, 108.046, -117.379, -93.366, -70.687 };
    
    DescPose descREF1A = { 72.975, -473.242, 270.399, 176.479, -0.129, -126.744 };
    JointPos jointREF1A = { 87.169, -86.509, 115.710, -117.341, -92.993, -56.034 };
    
    DescPose descREF1B = { 31.355, -473.238, 270.405, 176.480, -0.130, -126.745 };
    JointPos jointREF1B = { 82.117, -87.146, 116.470, -117.737, -93.145, -61.090 };

    rtn0 = robot->WireSearchStart(0, 10, 100, 0, 10, 100, 0);
    robot->MoveL(&jointREF0A, &descREF0A, 1, 0, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese); //起點
    robot->MoveL(&jointREF0B, &descREF0B, 1, 0, 10, 100, 100, -1, &exaxisPos, 1, 0, &offdese); //方向點
    rtn1 = robot->WireSearchWait("REF0");
    rtn2 = robot->WireSearchEnd(0, 10, 100, 0, 10, 100, 0);

    rtn0 = robot->WireSearchStart(0, 10, 100, 0, 10, 100, 0);
    robot->MoveL(&jointREF1A, &descREF1A, 1, 0, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese); //起點
    robot->MoveL(&jointREF1B, &descREF1B, 1, 0, 10, 100, 100, -1, &exaxisPos, 1, 0, &offdese); //方向點
    rtn1 = robot->WireSearchWait("REF1");
    rtn2 = robot->WireSearchEnd(0, 10, 100, 0, 10, 100, 0);

    rtn0 = robot->WireSearchStart(0, 10, 100, 0, 10, 100, 0);
    robot->MoveL(&jointREF0A, &descREF0A, 1, 0, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese); //起點
    robot->MoveL(&jointREF0B, &descREF0B, 1, 0, 10, 100, 100, -1, &exaxisPos, 1, 0, &offdese); //方向點
    rtn1 = robot->WireSearchWait("RES0");
    rtn2 = robot->WireSearchEnd(0, 10, 100, 0, 10, 100, 0);

    rtn0 = robot->WireSearchStart(0, 10, 100, 0, 10, 100, 0);
    robot->MoveL(&jointREF1A, &descREF1A, 1, 0, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese); //起點
    robot->MoveL(&jointREF1B, &descREF1B, 1, 0, 10, 100, 100, -1, &exaxisPos, 1, 0, &offdese); //方向點
    rtn1 = robot->WireSearchWait("RES1");
    rtn2 = robot->WireSearchEnd(0, 10, 100, 0, 10, 100, 0);

    vector <string> varNameRef = { "REF0", "REF1", "#", "#", "#", "#" };
    vector <string> varNameRes = { "RES0", "RES1", "#", "#", "#", "#" };
    int offectFlag = 0;
    DescPose offectPos = { 0, 0, 0, 0, 0, 0 };
    rtn0 = robot->GetWireSearchOffset(0, 0, varNameRef, varNameRes, offectFlag, offectPos);
    robot->PointsOffsetEnable(0, &offectPos);
    robot->MoveL(&jointStart, &descStart, 1, 0, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese);
    robot->MoveL(&jointEnd, &descEnd, 1, 0, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese);
    robot->PointsOffsetDisable();
    }

焊絲尋位開始
+++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0

.. code-block:: c++
    :linenos:

    /**
    * @brief  焊絲尋位開始
    * @param  [in] refPos  1-基準點 0-接觸點
    * @param  [in] searchVel   尋位速度 %
    * @param  [in] searchDis  尋位距離 mm
    * @param  [in] autoBackFlag 自動返回標誌，0-不自動；-自動
    * @param  [in] autoBackVel  自動返回速度 %
    * @param  [in] autoBackDis  自動返回距離 mm
    * @param  [in] offectFlag  1-帶偏移量尋位；0-示教點尋位
    * @return  錯誤碼
    */
     errno_t WireSearchStart(int refPos, float searchVel, int searchDis, int autoBackFlag, float autoBackVel, int autoBackDis, int offectFlag);

焊絲尋位結束
+++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0

.. code-block:: c++
    :linenos:

     /**
      * @brief  焊絲尋位結束
      * @param  [in] refPos  1-基準點 2-接觸點
      * @param  [in] searchVel   尋位速度 %
      * @param  [in] searchDis  尋位距離 mm
      * @param  [in] autoBackFlag 自動返回標誌，0-不自動；-自動
      * @param  [in] autoBackVel  自動返回速度 %
      * @param  [in] autoBackDis  自動返回距離 mm
      * @param  [in] offectFlag  1-帶偏移量尋位；2-示教點尋位
      * @return  錯誤碼
      */
     errno_t WireSearchEnd(int refPos, float searchVel, int searchDis, int autoBackFlag, float autoBackVel, int autoBackDis, int offectFlag);

計算焊絲尋位偏移量
+++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0

.. code-block:: c++
    :linenos:

     /**
      * @brief  計算焊絲尋位偏移量
      * @param  [in] seamType  焊縫類型
      * @param  [in] method   計算方法
      * @param  [in] varNameRef 基準點1-6，“#”表示無點變量
      * @param  [in] varNameRes 接觸點1-6，“#”表示無點變量
      * @param  [out] offectFlag 0-偏移量直接疊加到指令點；1-偏移量需要對指令點進行座標變換
      * @param  [out] offect 偏移位姿[x, y, z, a, b, c]
      * @return  錯誤碼
      */
     errno_t GetWireSearchOffset(int seamType, int method, std::vector<std::string> varNameRef, std::vector<std::string> varNameRes, int& offectFlag, DescPose& offect);

等待焊絲尋位完成
+++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0

.. code-block:: c++
    :linenos:

     /**
      * @brief  等待焊絲尋位完成
      * @return  錯誤碼
      */
     errno_t WireSearchWait(std::string varName);

焊絲尋位接觸點寫入數據庫
+++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

     /**
      * @brief  焊絲尋位接觸點寫入數據庫
      * @param  [in] varName  接觸點名稱 “RES0” ~ “RES99”
      * @param  [in] pos  接觸點數據[x, y, x, a, b, c]
      * @return  錯誤碼
      */
     errno_t SetPointToDatabase(std::string varName, DescPose pos);

機器人焊絲尋位代碼示例
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v2.1.5.0
    
.. code-block:: c++
    :linenos:

    int TestWireSearch(void)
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
      DescPose toolCoord(0, 0, 200, 0, 0, 0);
      robot.SetToolCoord(1, &toolCoord, 0, 0, 1, 0);
      DescPose wobjCoord(0, 0, 0, 0, 0, 0);
      robot.SetWObjCoord(1, &wobjCoord, 0);
      int rtn0, rtn1, rtn2 = 0;
      ExaxisPos exaxisPos = { 0, 0, 0, 0 };
      DescPose offdese = { 0, 0, 0, 0, 0, 0 };
      DescPose descStart = { 216.543, 445.175, 93.465, 179.683, 1.757, -112.641 };
      JointPos jointStart = { -128.345, -86.660, 114.679, -119.625, -89.219, 74.303 };
      DescPose descEnd = { 111.143, 523.384, 87.659, 179.703, 1.835, -97.750 };
      JointPos jointEnd = { -113.454, -81.060, 109.328, -119.954, -89.218, 74.302 };
      robot.MoveL(&jointStart, &descStart, 1, 1, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese);
      robot.MoveL(&jointEnd, &descEnd, 1, 1, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese);
      DescPose descREF0A = { 142.135, 367.604, 86.523, 179.728, 1.922, -111.089 };
      JointPos jointREF0A = { -126.794, -100.834, 128.922, -119.864, -89.218, 74.302 };
      DescPose descREF0B = { 254.633, 463.125, 72.604, 179.845, 2.341, -114.704 };
      JointPos jointREF0B = { -130.413, -81.093, 112.044, -123.163, -89.217, 74.303 };
      DescPose descREF1A = { 92.556, 485.259, 47.476, -179.932, 3.130, -97.512 };
      JointPos jointREF1A = { -113.231, -83.815, 119.877, -129.092, -89.217, 74.303 };
      DescPose descREF1B = { 203.103, 583.836, 63.909, 179.991, 2.854, -103.372 };
      JointPos jointREF1B = { -119.088, -69.676, 98.692, -121.761, -89.219, 74.303 };
      rtn0 = robot.WireSearchStart(0, 10, 100, 0, 10, 100, 0);
      robot.MoveL(&jointREF0A, &descREF0A, 1, 1, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese); //起點
      robot.MoveL(&jointREF0B, &descREF0B, 1, 1, 100, 100, 100, -1, &exaxisPos, 1, 0, &offdese); //方向點
      rtn1 = robot.WireSearchWait("REF0");
      rtn2 = robot.WireSearchEnd(0, 10, 100, 0, 10, 100, 0);
      rtn0 = robot.WireSearchStart(0, 10, 100, 0, 10, 100, 0);
      robot.MoveL(&jointREF1A, &descREF1A, 1, 1, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese); //起點
      robot.MoveL(&jointREF1B, &descREF1B, 1, 1, 100, 100, 100, -1, &exaxisPos, 1, 0, &offdese); //方向點
      rtn1 = robot.WireSearchWait("REF1");
      rtn2 = robot.WireSearchEnd(0, 10, 100, 0, 10, 100, 0);
      rtn0 = robot.WireSearchStart(0, 10, 100, 0, 10, 100, 0);
      robot.MoveL(&jointREF0A, &descREF0A, 1, 1, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese); //起點
      robot.MoveL(&jointREF0B, &descREF0B, 1, 1, 100, 100, 100, -1, &exaxisPos, 1, 0, &offdese); //方向點
      rtn1 = robot.WireSearchWait("RES0");
      rtn2 = robot.WireSearchEnd(0, 10, 100, 0, 10, 100, 0);
      rtn0 = robot.WireSearchStart(0, 10, 100, 0, 10, 100, 0);
      robot.MoveL(&jointREF1A, &descREF1A, 1, 1, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese); //起點
      robot.MoveL(&jointREF1B, &descREF1B, 1, 1, 100, 100, 100, -1, &exaxisPos, 1, 0, &offdese); //方向點
      rtn1 = robot.WireSearchWait("RES1");
      rtn2 = robot.WireSearchEnd(0, 10, 100, 0, 10, 100, 0);
      vector <string> varNameRef = { "REF0", "REF1", "#", "#", "#", "#" };
      vector <string> varNameRes = { "RES0", "RES1", "#", "#", "#", "#" };
      int offectFlag = 0;
      DescPose offectPos = { 0, 0, 0, 0, 0, 0 };
      rtn0 = robot.GetWireSearchOffset(0, 0, varNameRef, varNameRes, offectFlag, offectPos);
      robot.PointsOffsetEnable(0, &offectPos);
      robot.MoveL(&jointStart, &descStart, 1, 1, 100, 100, 100, -1, &exaxisPos, 0, 0, &offdese);
      robot.MoveL(&jointEnd, &descEnd, 1, 1, 100, 100, 100, -1, &exaxisPos, 1, 0, &offdese);
      robot.PointsOffsetDisable();
      robot.CloseRPC();
      return 0;

設置焊接電壓漸變開始
+++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

     /**
    * @brief 設置焊接電壓漸變開始
    * @param [in] IOType 控制類型；0-控制箱IO；1-數字通信協議(UDP);2-數字通信協議(ModbusTCP)
    * @param [in] voltageStart 起始焊接電壓(V)
    * @param [in] voltageEnd 終止焊接電壓(V)
    * @param [in] AOIndex 控制箱AO端口號(0-1)
    * @param [in] blend 是否平滑 0-不平滑；1-平滑
    * @return 錯誤碼
    */
    errno_t WeldingSetVoltageGradualChangeStart(int IOType, double voltageStart, double voltageEnd, int AOIndex, int blend);

設置焊接電壓漸變結束
+++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

     /**
      * @brief 設置焊接電壓漸變結束
      * @return 錯誤碼
      */
     errno_t WeldingSetVoltageGradualChangeEnd();

設置焊接電流漸變開始
+++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

     /**
      * @brief 設置焊接電流漸變開始
      * @param [in] IOType 控制類型；0-控制箱IO；1-數字通信協議(UDP);2-數字通信協議(ModbusTCP)
      * @param [in] voltageStart 起始焊接電流(A)
      * @param [in] voltageEnd 終止焊接電流(A)
      * @param [in] AOIndex 控制箱AO端口號(0-1)
      * @param [in] blend 是否平滑 0-不平滑；1-平滑
      * @return 錯誤碼
      */
     errno_t WeldingSetCurrentGradualChangeStart(int IOType, double currentStart, double currentEnd, int AOIndex, int blend);

設置焊接電流漸變結束
+++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
     * @brief 設置焊接電流漸變結束
     * @return 錯誤碼
     */
    errno_t WeldingSetCurrentGradualChangeEnd();
    
機器人焊接電流電壓漸變代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    int WeldparamChange(FRRobot* robot)
    {
      DescPose startdescPose = { -484.707, 276.996, -14.013, -37.657, -40.508, -1.548 };
      JointPos startjointPos = { -45.421, -75.673, 93.627, -104.302, -87.938, 6.005 };
      
      DescPose enddescPose = { -508.767, 137.109, -13.966, -37.639, -40.508, -1.559 };
      JointPos endjointPos = { -32.768, -80.947, 100.254, -106.201, -87.201, 18.648 };

      DescPose safedescPose = { -484.709, 294.436, 13.621, -37.660, -40.508, -1.545 };
      JointPos safejointPos = { -46.604, -75.410, 89.109, -100.003, -88.012, 4.823 };
      ExaxisPos exaxisPos = { 0, 0, 0, 0 };
      DescPose offdese = { 0, 0, 0, 0, 0, 0 };

      robot->WeldingSetCurrentRelation(0, 495, 1, 10, 0);
      robot->WeldingSetVoltageRelation(10, 45, 1, 10, 1);
      robot->MoveJ(&safejointPos, &safedescPose, 1, 0, 5, 100, 100, &exaxisPos, -1, 0, &offdese);
      int rtn = robot->WeldingSetCurrentGradualChangeStart(0, 260, 220, 0, 0);
      cout << "WeldingSetCurrentGradualChangeStart rtn is " << rtn << endl;
      rtn = robot->WeldingSetVoltageGradualChangeStart(0, 25, 22, 1, 0);
      cout << "WeldingSetVoltageGradualChangeStart rtn is " << rtn << endl;
      rtn = robot->ArcWeldTraceControl(1, 0, 1, 0.08, 5, 5, 300, 1, 0.06, 4, 4, 300, 1, 0, 4, 1, 10, 0, 0);
      cout << "ArcWeldTraceControl rtn is " << rtn << endl;
      robot->MoveJ(&startjointPos, &startdescPose, 1, 0, 5, 100, 100, &exaxisPos, -1, 0, &offdese);
      
      robot->ARCStart(0, 0, 10000);
      robot->WeaveStart(0);
      robot->WeaveChangeStart(2, 1, 24, 36);
      robot->MoveL(&endjointPos, &enddescPose, 1, 0, 100, 100, 2, -1, &exaxisPos, 0, 0, &offdese);
      robot->ARCEnd(0, 0, 10000);
      robot->WeaveChangeEnd();
      robot->WeaveEnd(0);
      robot->ArcWeldTraceControl(0, 0, 1, 0.08, 5, 5, 300, 1, 0.06, 4, 4, 300, 1, 0, 4, 1, 10, 0, 0);
      robot->WeldingSetCurrentGradualChangeEnd();
      robot->WeldingSetVoltageGradualChangeEnd();
      return 0;
    }

設定自訂擺動參數
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v3.8.6
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設定自訂擺動參數
    * @param [in] id 自訂擺動編號：0-2
    * @param [in] pointNum 擺動點位個數 0-10
    * @param [in] point 移動端點資料x,y,z
    * @param [in] stayTime 擺動停留時間ms
    * @param [in] frequency 擺動頻率 Hz
    * @param [in] incStayType 等待模式：0-週期不包含等待時間；1-週期包含等待時間
    * @param [in] stationary 擺動位置等待：0-等待時間內繼續運動；1-等待時間內位置靜止
    * @return 錯誤碼
    */
    errno_t CustomWeaveSetPara(int id, int pointNum, DescTran point[10], double stayTime[10], double frequency, int incStayType, int stationary);
                
取得自訂擺動參數
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v3.8.6
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 取得自訂擺動參數
    * @param [in] id 自訂擺動編號：0-2
    * @param [out] pointNum 擺動點位個數 0-10
    * @param [out] point 移動端點資料x,y,z
    * @param [out] stayTime 擺動停留時間ms
    * @param [out] frequency 擺動頻率 Hz
    * @param [out] incStayType 等待模式：0-週期不包含等待時間；1-週期包含等待時間
    * @param [out] stationary 擺動位置等待：0-等待時間內繼續運動；1-等待時間內位置靜止
    * @return 錯誤碼
    */
    errno_t CustomWeaveGetPara(int id, int& pointNum, DescTran point[10], double stayTime[10], double& frequency, int& incStayType, int& stationary);
                    
自訂擺動參數程式碼範例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C++SDK-v3.8.6
    
.. code-block:: c++
    :linenos:

    int TestCustomWeaveSetPara()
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
      DescTran point[10] = {}; 
      point[0].x = -3;
      point[0].y = -3;
      point[0].z = 0;
      point[1].x = -6;
      point[1].y = 0;
      point[1].z = 0;
      point[2].x = -3;
      point[2].y = 3;
      point[2].z = 0;
      point[3].x = 0;
      point[3].y = 0;
      point[3].z = 0;
      double stayTime[10] = { 0,0,0,0,0,0,0,0,0,0 };
      rtn = robot.CustomWeaveSetPara(2, 4, point, stayTime, 1.000, 0, 0);
      printf("CustomWeaveSetPara rtn is %d\n", rtn);
      robot.Sleep(1000);
      int pointNum = 0;
      double frequency;
      int incStayType;
      int stationary;
      robot.CustomWeaveGetPara(2, pointNum, point, stayTime, frequency, incStayType, stationary);
      printf("pointNum is %d\n", pointNum);
      for (int i = 0; i < pointNum; i++)
      {
        printf("point %d, point x y z %f %f %f\n", i, point[i].x, point[i].y, point[i].z);
      }
      printf("fre is %f, stay is %d %d \n", frequency, incStayType, stationary);
      robot.WeaveSetPara(0, 9, 1.000000, 1, 5.000000, 6.000000, 5.000000, 50, 100, 100, 0, 1, 0.000000, 0.000000);
      DescPose desc_p1 = { -288.650, 367.807, 288.404, 0.000, -0.001, 0.001 };
      DescPose desc_p2 = { -431.714, 367.815, 288.415, 0.001, 0.001, 0.000 };
      DescPose desc_p3 = { -348.666, 427.798, 288.404, -0.000, -0.000, 0.001 };
      JointPos j1 = { 140.656, -84.560, -91.707, -93.734, 90.000, 50.655 };
      JointPos j2 = { 149.873, -98.298, -77.599, -94.103, 90.000, 59.873 };
      JointPos j3 = { 139.773, -96.173, -80.014, -93.814, 90.000, 49.772 };
      ExaxisPos epos = {};
      DescPose offset_pos = {};
      robot.MoveJ(&j1, &desc_p1, 3, 0, 100, 100, 100, &epos, -1, 0, &offset_pos);
      robot.WeaveStart(0);
      robot.Circle(&j3, &desc_p3, 3, 0, 100, 100, &epos, &j2, &desc_p2, 3, 0, 100, 100, &epos, 10, -1, &offset_pos);
      robot.WeaveEnd(0);
      robot.MoveJ(&j1, &desc_p1, 3, 0, 100, 100, 100, &epos, -1, 0, &offset_pos);
      robot.WeaveStart(0);
      robot.MoveC(&j3, &desc_p3, 3, 0, 100, 100, &epos, 0, &offset_pos, &j2, &desc_p2, 3, 0, 100, 100, &epos, 0, &offset_pos, 10, -1); 
      robot.WeaveEnd(0);
      robot.MoveJ(&j1, &desc_p1, 3, 0, 100, 100, 100, &epos, -1, 0, &offset_pos);
      robot.WeaveStart(0);
      robot.MoveL(&j2, &desc_p2, 3, 0, 100, 100, 10, -1, &epos, 0, 0, &offset_pos, 0, 100);
      robot.WeaveEnd(0);
      robot.CloseRPC();
    }

雷射焊機參數配置
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 雷射焊機參數配置
    * @param[in] io_type 通訊類型 0-IO 1-UDP
    * @param[in] num 需要設置的組號（1~10）
    * @param[in] scanSpeed 掃描速度
    * @param[in] scanWidth 掃描寬度
    * @param[in] peakPower 峰值功率
    * @param[in] dutyCycle 占空比
    * @param[in] freq 頻率
    * @return 錯誤碼
    */
    errno_t SetLaserWeldingParam(int io_type, int num, int scanSpeed, int scanWidth, int peakPower, int dutyCycle, int freq);
                        
設置雷射焊接開始停止
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置雷射焊接開始停止
    * @param[in] io_type 通訊類型 0-IO 1-UDP
    * @param[in] status 控制字 0-收光 1-出光
    * @param[in] max_waittime 最大等待時間，單位毫秒，預設10000
    * @return 錯誤碼
    */
    errno_t SetLaserWeldingStartEnd(int io_type, int status, int max_waittime = 10000);
                        
雷射焊機使能去使能
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 雷射焊機使能去使能
    * @param[in] io_type 通訊類型 0-IO 1-UDP
    * @param[in] status 0-去使能 1-使能
    * @return 錯誤碼
    */
    errno_t SetLaserWeldingEnable(int io_type, int status);

雷射焊機故障復位
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 雷射焊機故障復位
    * @param[in] io_type 通訊類型 0-IO 1-UDP
    * @param[in] status 控制字 0-無效 1-故障復位
    * @return 錯誤碼
    */
    errno_t ResetLaserWeldingErr(int io_type, int status);

獲取雷射焊機運行狀態
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取雷射焊機運行狀態
    * @param[in] io_type 通訊類型 0-IO 1-UDP
    * @param[out] status 控制字 0-停機 1-運行
    * @return 錯誤碼
    */
    errno_t GetLaserWeldingRunningState(int io_type, int& status);

獲取雷射焊機故障狀態
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取雷射焊機故障狀態
    * @param[in] io_type 通訊類型 0-IO 1-UDP
    * @param[out] status 0-無故障 1-存在故障
    * @return 錯誤碼
    */
    errno_t GetLaserWeldingErrState(int io_type, int& status);
    
獲取雷射焊機配置參數
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取雷射焊機配置參數
    * @param[in] num 需要設置的組號（1~10）
    * @param[out] scanSpeed 掃描速度
    * @param[out] scanWidth 掃描寬度
    * @param[out] peakPower 峰值功率
    * @param[out] dutyCycle 占空比
    * @param[out] freq 頻率
    * @return 錯誤碼
    */
    errno_t GetLaserWeldingParamTarget(int num, int& scanSpeed, int& scanWidth, int& peakPower, int& dutyCycle, int& freq);

獲取當前雷射焊機生效的配置參數
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取當前雷射焊機生效的配置參數
    * @param[in] io_type 通訊類型 0-IO 1-UDP
    * @param[out] scanSpeed 掃描速度
    * @param[out] scanWidth 掃描寬度
    * @param[out] peakPower 峰值功率
    * @param[out] dutyCycle 占空比
    * @param[out] freq 頻率
    * @return 錯誤碼，0表示成功，非0表示失敗
    */
    errno_t GetLaserWeldingParamActual(int io_type, int& scanSpeed, int& scanWidth, int& peakPower, int& dutyCycle, int& freq);

配置雷射焊機擴展IO使能DO端口
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 配置雷射焊機擴展IO使能DO端口
    * @param[in] ctrlModeDONum 雷射焊機使能的擴展DO端口號
    * @return 錯誤碼，0表示成功，非0表示失敗
    */
    errno_t SetLaserWeldingEnableExtDoNum(int ctrlModeDONum);

配置雷射焊機擴展IO啟動DO端口
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 配置雷射焊機擴展IO啟動DO端口
    * @param[in] ctrlModeDONum 雷射焊機啟動（出光收光）的擴展DO端口號
    * @return 錯誤碼，0表示成功，非0表示失敗
    */
    errno_t SetLaserWeldingStartExtDoNum(int ctrlModeDONum);

配置雷射焊機擴展IO故障復位DO端口
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 配置雷射焊機擴展IO故障復位DO端口
    * @param[in] ctrlModeDONum 雷射焊機故障復位的擴展DO端口號
    * @return 錯誤碼，0表示成功，非0表示失敗
    */
    errno_t SetLaserWeldingErrResetExtDoNum(int ctrlModeDONum);
    
配置雷射焊機擴展IO運行狀態（出光狀態）DI端口
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 配置雷射焊機擴展IO運行狀態（出光狀態）DI端口
    * @param[in] diNum 配置雷射焊機運行狀態（出光狀態）擴展DI端口
    * @return 錯誤碼，0表示成功，非0表示失敗
    */
    errno_t SetLaserWeldingRunningStateExtDiNum(int diNum);
    
配置雷射焊機擴展IO故障狀態DI端口
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 配置雷射焊機擴展IO故障狀態DI端口
    * @param[in] diNum 配置雷射焊機故障狀態擴展DI端口
    * @return 錯誤碼，0表示成功，非0表示失敗
    */
    errno_t SetLaserWeldingErrStateExtDiNum(int diNum);
        
雷射焊接代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    int TestLaserWeld()
    {
        ROBOT_STATE_PKG pkg = {};
        FRRobot robot;
        robot.LoggerInit();
        robot.SetLoggerLevel(1);
        robot.SetReConnectParam(true, 300000, 500);
        int rtn = robot.RPC("192.168.58.2");
        if (rtn != 0)
        {
            return -1;
        }
        rtn = robot.ExtDevLoadUDPDriver();
        if (rtn != 0) 
        {
            std::cout << "Failed to load UDP driver, error code: " << rtn << std::endl;
        }
        robot.Sleep(1000);
        rtn = robot.SetLaserWeldingParam(1, 3, 2000, 3, 1500, 100, 1000);
        if (rtn != 0) 
        {
            std::cout << "SetLaserWeldingParam failed, error code: " << rtn << std::endl;
        }
        else 
        {
            std::cout << "SetLaserWeldingParam success" << std::endl;
        }
        rtn = robot.SetLaserWeldingStartExtDoNum(1);
        if (rtn != 0) 
        {
            std::cout << "SetLaserWeldingStartExtDoNum failed, error code: " << rtn << std::endl;
        }
        rtn = robot.Mode(0);
        if (rtn != 0) 
        {
            std::cout << "Set mode 0 failed, error code: " << rtn << std::endl;
        }
        robot.Sleep(1000);
        DescPose desc_pos1(-303.721, -206.960, 297.105, 152.209, 19.857, 109.166);
        DescPose desc_pos2(-301.575, -254.888, 284.786, 155.919, 26.946, 111.629);
        DescPose desc_safe(-344.386, -280.830, 435.073, 173.835, 15.333, 124.931);
        JointPos jointPos1(9.827, -99.740, 120.088, -78.900, -77.241, -17.904);
        JointPos jointPos2(15.251, -96.456, 120.138, -84.664, -68.542, -17.843);
        JointPos jointSafe(19.142, -98.078, 101.493, -83.078, -77.070, -17.794);
        ExaxisPos exaxis(0.0, 0.0, 0.0, 0.0);
        DescPose offset(0.0, 0.0, 0.0, 0.0, 0.0, 0.0);
        int error = robot.MoveL(&desc_pos1,0, 0, 100, 100, 100, -1, 0, &exaxis, 0, 0, &offset, -1, 0);
        std::cout << "MoveL to pos1 return: " << error << std::endl;
        rtn = robot.SetLaserWeldingStartEnd(1, 1, 10000);
        if (rtn != 0)
        {
            std::cout << "SetLaserWeldingStartEnd (start) failed, error code: " << rtn << std::endl;
        }
        else 
        {
            std::cout << "Laser started" << std::endl;
        }
        rtn = robot.MoveL(&desc_pos2,0, 0, 30, 100, 100, -1, 0, &exaxis, 0, 0, &offset, -1, 0);
        std::cout << "MoveL to pos2 return: " << rtn << std::endl;
        rtn = robot.SetLaserWeldingStartEnd(1, 0, 10000);
        if (rtn != 0)
        {
            std::cout << "SetLaserWeldingStartEnd (stop) failed, error code: " << rtn << std::endl;
        }
        else 
        {
            std::cout << "Laser stopped" << std::endl;
        }
        robot.Sleep(500);
        rtn = robot.MoveL(&desc_safe, 0, 0, 100, 100, 100, -1, 0, &exaxis, 0, 0, &offset, -1, 0);
        std::cout << "MoveL to safe_pos return: " << rtn << std::endl;
        rtn = robot.Mode(1);
        if (rtn != 0) 
        {
            std::cout << "Set mode 1 failed, error code: " << rtn << std::endl;
        }
        robot.Sleep(1000);
        robot.CloseRPC();
        robot.Sleep(1000);
        std::cout << "Test completed" << std::endl;
        return 0;
    }

設置擺動結束回週期零點
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置擺動結束回週期零點
    * @param [in] flag 擺動結束是否回週期零點；0-不回週期零點；1-回週期零點
    * @return 錯誤碼
    */
    errno_t SetWeaveBackCenterConfig(int flag);
            
獲取擺動結束回週期零點參數
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取擺動結束回週期零點參數
    * @param [out] flag 擺動結束是否回週期零點；0-不回週期零點；1-回週期零點
    * @return 錯誤碼
    */
    errno_t GetWeaveBackCenterConfig(int& flag);
            
擺動結束回週期零點代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    int TestSplineWeaveBackCenter()
    {
    ROBOT_STATE_PKG pkg = {};
    FRRobot robot;
    robot.LoggerInit();
    robot.SetLoggerLevel(1);
    robot.SetReConnectParam(true, 30000, 500);
    int rtn = robot.SetCmdRpyCallback(UDPFrameCallBack);
    printf("SetCmdRpyCallback rtn is %d\n", rtn);
    rtn = robot.RPC("192.168.58.2");
    if (rtn != 0)
    {
        return -1;
    }
    JointPos j1(9.000, -66.067, 67.706, -103.217, -90.151, 100.669);
    JointPos j2(-4.660, -107.973, 103.734, -76.214, -89.999, 90.886);
    JointPos j3(-36.762, -77.380, 91.364, -127.159, -90.024, 54.833);
    JointPos j4(-62.875, -89.460, 86.437, -77.030, -90.012, 31.539);
    DescPose desc_pos1(-654.129, -235.344, 246.543, 6.010, -11.535, -176.787);
    DescPose desc_pos2(-273.710, -100.871, 280.935, 5.692, 9.522, 179.512);
    DescPose desc_pos3(-566.093, 311.278, 215.008, -10.453, -17.486, -174.209);
    DescPose desc_pos4(-246.558, 328.240, 292.173, 13.912, 4.437, -179.067);
    DescPose offset_pos(0, 0, 0, 0, 0, 0);
    ExaxisPos epos(0, 0, 0, 0);
    int tool = 2;
    int user = 0;
    float vel = 100.0;
    float acc = 100.0;
    float ovl = 20;
    float oacc = 100.0;
    float blendT = 0.0;
    float blendR = 0.0;
    uint8_t flag = 0;
    uint8_t search = 0;
    int blendMode = 0;
    int velAccMode = 0;
    robot.SetSpeed(1);
    robot.SetWeaveBackCenterConfig(1);
    int weaveBackConfig = 0;
    robot.GetWeaveBackCenterConfig(weaveBackConfig);
    printf("GetWeavebackCenterConfig %d: \n", weaveBackConfig);
    rtn = robot.MoveJ(&j1, &desc_pos1, tool, user, vel, acc, 100.0, &epos, blendT, flag, &offset_pos);
    robot.WeaveStart(0);
    robot.NewSplineStart(0, 6000);
    robot.NewSplinePoint(&j1, &desc_pos1, tool, user, vel, acc, ovl, -1, 0);
    robot.NewSplinePoint(&j2, &desc_pos2, tool, user, vel, acc, ovl, -1, 0);
    robot.NewSplinePoint(&j3, &desc_pos3, tool, user, vel, acc, ovl, -1, 0);
    robot.NewSplinePoint(&j4, &desc_pos4, tool, user, vel, acc, ovl, -1, 1);
    robot.NewSplineEnd();
    }

設置擺動實時偏移
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置擺動實時偏移
    * @param [in] offset 實時偏移量[mm，°]
    * @return 錯誤碼
    */
    errno_t SetWeaveOffsetRT(DescPose offset);

擺動實時調速和偏移代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    int TestWeaveSpeedAndOffset()
    {
    ROBOT_STATE_PKG pkg = {};
    FRRobot robot;
    robot.LoggerInit();
    robot.SetLoggerLevel(1);
    robot.SetReConnectParam(true, 30000, 500);
    int rtn = robot.RPC("192.168.58.2");
    if (rtn != 0)
    {
        return 0;
    }
        std::cout << "============================================================" << std::endl;
    std::cout << " 擺動調速與實時偏移測試" << std::endl;
    std::cout << "============================================================" << std::endl;
    ExaxisPos epos(0, 0, 0, 0);
    DescPose offset_pos(0, 0, 0, 0, 0, 0);
    JointPos j1(5.027, -84.331, -75.139, -103.690, 86.379, 20.794);
    DescPose d1(324.752, -83.339, 366.314, -172.321, -0.936, -106.047);
    JointPos j2(-35.335, -117.598, -57.174, -95.234, 90.001, -19.560);
    DescPose d2(324.999, -355.439, 260.000, 179.995, 0.003, -105.775);
    JointPos j3(59.787, -117.594, -57.183, -95.222, 90.006, 75.562);
    DescPose d3(324.998, 355.441, 260.002, 179.995, 0.003, -105.775);
    // ---- Step 1: MoveJ到起始點 ----
    std::cout << "\nStep 1: MoveJ to start point" << std::endl;
    rtn = robot.MoveJ(&j1, &d1, 1, 0, 100, 100, 50, &epos, -1, 0, &offset_pos);
    std::cout << " MoveJ(j1) rtn=" << rtn << std::endl;
    std::this_thread::sleep_for(std::chrono::milliseconds(500));
    // ---- Step 2: MoveJ到擺動入口 ----
    std::cout << "\nStep 2: MoveJ to weave entry point" << std::endl;
    rtn = robot.MoveJ(&j2, &d2, 1, 0, 100, 100, 50, &epos, -1, 0, &offset_pos);
    std::cout << " MoveJ(j2) rtn=" << rtn << std::endl;
    std::this_thread::sleep_for(std::chrono::milliseconds(500));
    // ---- Step 3: WeaveStart, 啟動擺動MoveL執行緒 ----
    std::cout << "\nStep 3: WeaveStart + MoveL in background thread" << std::endl;
    robot.WeaveStart(0);
    std::atomic<bool> weaveRunning(true);
    std::thread weaveThread([&]() {
        rtn = robot.MoveL(&j3, &d3, 1, 0, 100, 100, 5, -1, 0, &epos, 0, 0, &offset_pos, 5, 0, 0, 10);
        std::cout << " MoveL(weave) thread finished, rtn=" << rtn << std::endl;
        weaveRunning = false;
        });
    weaveThread.detach(); // 背景運行
    std::this_thread::sleep_for(std::chrono::milliseconds(500)); // 等待運動開始
    // ---- Step 4: 調速測試(主執行緒，擺動MoveL背景運行) ----
    std::cout << "\nStep 4: SetSpeed test during weaving" << std::endl;
    std::vector<int> speedValues = { 20, 50, 80, 30, 60, 10 };
    for (int speed : speedValues)
    {
        if (!weaveRunning.load()) break;
        rtn = robot.SetSpeedInstant(speed);
        robot.GetRobotRealTimeState(&pkg);
        std::cout << " SetSpeed(" << speed << ") -> rtn=" << rtn
        << ", TCP_CmpSpeed=" << pkg.target_TCP_CmpSpeed << std::endl;
        std::this_thread::sleep_for(std::chrono::milliseconds(5000));
    }
    std::this_thread::sleep_for(std::chrono::milliseconds(5000));
    // ---- Step 5: SetWeaveOffsetRT偏移測試(主執行緒，擺動MoveL背景運行) ----
    std::cout << "\nStep 5: SetWeaveOffsetRT test (50 iterations, delta=0.1)" << std::endl;
    double accumOffset = 0.0;
    for (int i = 0; i < 50 && weaveRunning.load(); i++)
    {
        accumOffset += 1;
        DescPose weaveOffset(0, 0, accumOffset, 0, 0, 0);
        rtn = robot.SetWeaveOffsetRT(weaveOffset);
        robot.GetRobotRealTimeState(&pkg);
        std::cout << " [" << (i + 1) << "/50] SetWeaveOffsetRT(x=" << accumOffset << ") -> rtn=" << rtn
        << ", TCP_pos=(" << pkg.tl_cur_pos[0] << "," << pkg.tl_cur_pos[1] << "," << pkg.tl_cur_pos[2] << ")"
        << std::endl;
        std::this_thread::sleep_for(std::chrono::milliseconds(200));
    }
    // ---- Step 6: 等待擺動MoveL完成, WeaveEnd ----
    std::cout << "\nStep 6: Wait for weave MoveL, then WeaveEnd" << std::endl;
    // 由於使用了 detach，這裡需要等待 weaveRunning 變為 false
    while (weaveRunning.load()) 
    {
        std::this_thread::sleep_for(std::chrono::milliseconds(100));
    }
    robot.WeaveEnd(0);
    std::this_thread::sleep_for(std::chrono::milliseconds(500));
    // ---- Step 7: MoveL返回起始點 ----
    std::cout << "\nStep 7: MoveL back to start" << std::endl;
    rtn = robot.MoveL(&j1, &d1, 1, 0, 100, 100, 50, -1, 0, &epos, 0, 0, &offset_pos, 50, 0, 0, 10);
    std::cout << " MoveL(back) rtn=" << rtn << std::endl;
    robot.GetRobotRealTimeState(&pkg);
    std::cout << "\n Final robot state: main_code=" << pkg.main_code
        << ", sub_code=" << pkg.sub_code << std::endl;
    std::cout << "============================================================" << std::endl;
    std::cout << " 擺動調速與實時偏移測試 完成" << std::endl;
    std::cout << "============================================================" << std::endl;
    }

設置運動實時偏移
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置運動實時偏移
    * @param [in] mode 擺動坐標系；0-工件坐標系；1-基坐標系；2-工具坐標系；3-擺動坐標系
    * @param [in] offset 實時偏移量[mm，°]
    * @return 錯誤碼
    */
    errno_t SetCartOffsetRT(int mode, DescPose offset);

設置運動實時偏移代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    void cartOffsetPos(FRRobot* pRobot)
    {
        double inputVal = 0.0;
        while (true)
        {
            std::cout << "Please input offset y value: ";
            if (std::cin >> inputVal)
            {
                DescPose offsetPos = {};
                offsetPos.tran.y = inputVal;
                pRobot->SetCartOffsetRT(1, offsetPos);
            }
            else
            {
                // 輸入錯誤，清空cin狀態
                std::cin.clear();
                std::cin.ignore();
                std::cout << "Invalid number!" << std::endl;
            }
        }
    }
    int TestSetCartOffsetRT()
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
        std::thread th(cartOffsetPos, &robot);
        JointPos j1(-72.561, -38.933, 92.047, -143.101, -90.000, 17.439);
        JointPos j2(-100.211, -44.358, 105.565, -151.192, -90.007, -10.211);
        DescPose d1(-300.008, 599.999, -199.999, -0.013, -0.004, 0.000);
        DescPose d2(-0.004, 599.977, -200.038, -0.017, -0.004, 0.000);
        ExaxisPos ex(0.0, 0.0, 0.0, 0.0);
        DescPose zeroOff(0.0, 0.0, 0.0, 0.0, 0.0, 0.0);
        while (true)
        {
            rtn = robot.MoveL(&j1, &d1, 1, 0, 100, 100, 100, -1, 0, &ex, 0, 0, &zeroOff, 100, 0, 0, 10);
            rtn = robot.MoveL(&j2, &d2, 1, 0, 100, 100, 100, -1, 0, &ex, 0, 0, &zeroOff, 100, 0, 0, 10);
        }
        robot.CloseRPC();
        robot.Sleep(1000);
        return 0;
    }

設置焊接類型
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置焊接類型
    * @param [in] type 0-電弧焊；1-激光焊
    * @return 錯誤碼
    */
    errno_t SetWeldType(int type);

設置焊機廠商
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置焊機廠商
    * @param [in] value 101-麥格米特；102-OTC；103-松下；104-米勒；1001-everlast激光焊
    * @return 錯誤碼
    */
    errno_t SetWeldCompany(int value);

設置送絲速度
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置送絲速度
    * @param [in] io_type 0-IO；1-UDP；2-modbusTCP
    * @param [in] status 送絲速度值
    * @return 錯誤碼
    */
    errno_t SetWeldWFS(int io_type, double status);

設置焊接弧長
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:
    
    /**
    * @brief 設置焊接弧長
    * @param [in] io_type 0-IO；1-UDP；2-modbusTCP
    * @param [in] status 弧長
    * @return 錯誤碼
    */
    errno_t SetWeldArcLen(int io_type, int status);

設置電弧控制值
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置電弧控制值
    * @param [in] io_type 0-IO；1-UDP；2-modbusTCP
    * @param [in] status 電弧控制值
    * @return 錯誤碼
    */
    errno_t SetWeldArcCtrl(int io_type, int status);

設置程序槽號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置程序槽號
    * @param [in] io_type 0-IO；1-UDP；2-modbusTCP
    * @param [in] status 程序槽號值
    * @return 錯誤碼
    */
    errno_t SetWeldSlot(int io_type, int status);

設置"禁止焊接"DO
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置"禁止焊接"DO
    * @param [in] io_type 0-IO；1-UDP；2-modbusTCP
    * @param [in] status 0-關閉"禁止焊接"；1-開啟"禁止焊接"
    * @return 錯誤碼
    */
    errno_t SetWeldDisable(int io_type, int status);

設置送絲速度UDP自定義控制字序號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置送絲速度UDP自定義控制字序號
    * @param [in] udpNum UDP自定義控制字序號，默認44
    * @return 錯誤碼
    */
    errno_t SetweldWFSUdpNum(int udpNum);

設置弧長UDP自定義控制字序號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置弧長UDP自定義控制字序號
    * @param [in] udpNum UDP自定義控制字序號，默認45
    * @return 錯誤碼
    */
    errno_t SetWeldArcLenUdpNum(int udpNum);

設置電弧控制UDP自定義控制字序號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置電弧控制UDP自定義控制字序號
    * @param [in] udpNum UDP自定義控制字序號，默認46
    * @return 錯誤碼
    */
    errno_t SetWeldArcCtrlUdpNum(int udpNum);

設置程序槽號UDP自定義控制字序號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置程序槽號UDP自定義控制字序號
    * @param [in] udpNum UDP自定義控制字序號，默認47
    * @return 錯誤碼
    */
    errno_t SetWeldSlotUdpNum(int udpNum);

設置"禁止焊接"UDP擴展DO序號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置"禁止焊接"UDP擴展DO序號
    * @param [in] DONum UDP擴展DO序號，默認18
    * @return 錯誤碼
    */
    errno_t SetWeldDisableExtDoNum(int DONum);

設置"協同狀態"UDP擴展DI序號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置"協同狀態"UDP擴展DI序號
    * @param [in] DINum UDP擴展DI序號，默認-1不啟用
    * @return 錯誤碼
    */
    errno_t SetWeldSynStateExtDINum(int DINum);

焊機設置代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    int TestWeldSetParam()
    {
        ROBOT_STATE_PKG pkg = {};
        FRRobot robot;
        robot.LoggerInit();
        robot.SetLoggerLevel(1);
        robot.SetReConnectParam(true, 300000, 500);
        robot.AddRobotRealtimeState(RobotState::WeldVoltage);
        robot.AddRobotRealtimeState(RobotState::WeldCurrent);
        int rtn = robot.RPC("192.168.58.2");
        if (rtn != 0)
        {
            return -1;
        }
        JointPos j1(-115.844, -49.503, 92.747, -133.077, -89.998, -25.868);
        JointPos j2(-149.585, -45.684, 82.489, -126.665, -90.092, -59.608);
        DescPose d1(198.357, 643.556, 103.910, 179.851, 0.075, 0.023);
        DescPose d2(565.183, 449.906, 118.825, 179.849, 0.074, 0.023);
        ExaxisPos ex(0.0f, 0.0f, 0.0f, 0.0f);
        DescPose zeroOff(0.0f, 0.0f, 0.0f, 0.0f, 0.0f, 0.0f);
        // 1) 選擇電弧焊、米勒焊機；之後 io_type=1 即按 UDP 鏈路下發
        rtn = robot.SetWeldType(0);                 // 0-電弧焊；1-激光焊
        printf("SetWeldType(電弧焊): %d\n", rtn);
        rtn = robot.SetWeldCompany(104);            // 104-米勒
        printf("SetWeldCompany(米勒): %d\n", rtn);
        rtn = robot.ExtDevLoadUDPDriver();          // 建立機器人 UDP 外設通信
        printf("ExtDevLoadUDPDriver: %d\n", rtn);
        robot.Sleep(2000);
        rtn = robot.MoveL(&j1, &d1, 0, 0, 100, 100, 100, -1, 0, &ex, 0, 0, &zeroOff, 100, 0, 0, 10);
        printf("moveL errcode:%d\n", rtn);
        // 2) 默認控制字 44~47 → D242~D245
        rtn = robot.SetweldWFSUdpNum(44);
        printf("SetweldWFSUdpNum(44): %d\n", rtn);
        rtn = robot.SetWeldArcLenUdpNum(45);
        printf("SetWeldArcLenUdpNum(45): %d\n", rtn);
        rtn = robot.SetWeldArcCtrlUdpNum(46);
        printf("SetWeldArcCtrlUdpNum(46): %d\n", rtn);
        rtn = robot.SetWeldSlotUdpNum(47);
        printf("SetWeldSlotUdpNum(47): %d\n", rtn);
        robot.Sleep(3000);
        rtn = robot.SetWeldWFS(1, 300.0);           // 送絲速度 300（double）
        printf("SetWeldWFS(300): %d\n", rtn);
        rtn = robot.SetWeldArcLen(1, 0);            // 弧長 0（500 為中值）
        printf("SetWeldArcLen(0): %d\n", rtn);
        rtn = robot.SetWeldArcCtrl(1, 25);          // 電弧控制 25（默認值）
        printf("SetWeldArcCtrl(25): %d\n", rtn);
        rtn = robot.SetWeldSlot(1, 1);              // 程序槽號 1
        printf("SetWeldSlot(1): %d\n", rtn);
        printf(">>> 請確認 PLC D242~D245 已更新為 300/0/25/1\n");
        robot.Sleep(3000);
        rtn = robot.MoveL(&j2, &d2, 0, 0, 100, 100, 100, -1, 0, &ex, 0, 0, &zeroOff, 100, 0, 0, 10);
        printf("moveL errcode:%d\n", rtn);
        // 3) 自定義控制字改為 48~51 → D246~D249
        rtn = robot.SetweldWFSUdpNum(48);
        printf("SetweldWFSUdpNum(48): %d\n", rtn);
        rtn = robot.SetWeldArcLenUdpNum(49);
        printf("SetWeldArcLenUdpNum(49): %d\n", rtn);
        rtn = robot.SetWeldArcCtrlUdpNum(50);
        printf("SetWeldArcCtrlUdpNum(50): %d\n", rtn);
        rtn = robot.SetWeldSlotUdpNum(51);
        printf("SetWeldSlotUdpNum(51): %d\n", rtn);
        robot.Sleep(3000);
        // 4) 連續10個循環寫入同一組控制字(48~51)：4個值每輪+1，間隔2秒，便於PLC觀察D246~D249
        for (int i = 1; i <= 10; i++)
        {
            double wfs = 350.0 + i;
            int arcLen = 10 + i;
            int arcCtrl = 30 + i;
            int slot = 1 + (i - 1) % 8;             // 槽號範圍 1~8，超出後回繞
            rtn = robot.SetWeldWFS(1, wfs);
            rtn = robot.SetWeldArcLen(1, arcLen);
            rtn = robot.SetWeldArcCtrl(1, arcCtrl);
            rtn = robot.SetWeldSlot(1, slot);
            printf(">>> [%d/10] D246~D249 應更新為 %.2f/%d/%d/%d\n", i, wfs, arcLen, arcCtrl, slot);
            robot.Sleep(500);
        }
        rtn = robot.MoveL(&j1, &d1, 0, 0, 100, 100, 100, -1, 0, &ex, 0, 0, &zeroOff, 100, 0, 0, 10);
        printf("moveL errcode:%d\n", rtn);
        // 5) 禁止焊接：擴展DO序號默認18，對應 D257 的 bit2
        rtn = robot.SetWeldDisableExtDoNum(18);
        printf("SetWeldDisableExtDoNum(18): %d\n", rtn);
        rtn = robot.SetWeldDisable(1, 1);
        printf("SetWeldDisable(1): %d\n", rtn);
        printf(">>> 請確認 PLC D257.2 已置 1，5 秒後自動恢復為 0\n");
        robot.Sleep(1500);
        rtn = robot.SetWeldDisable(1, 0);
        printf("SetWeldDisable(0): %d\n", rtn);
        rtn = robot.MoveL(&j2, &d2, 0, 0, 100, 100, 100, -1, 0, &ex, 0, 0, &zeroOff, 100, 0, 0, 10);
        printf("moveL errcode:%d\n", rtn);
        robot.Sleep(1000);
        robot.CloseRPC();
        robot.Sleep(1000);
    }

獲取"協同狀態"
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取"協同狀態"
    * @param [in] io_type 0-IO；1-UDP；2-modbusTCP
    * @param [out] synState 0-非協同；1-協同
    * @return 錯誤碼
    */
    errno_t GetWeldSynState(int io_type, int& synState);

設置"送絲速度"UDP自定義狀態字序號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 設置"送絲速度"UDP自定義狀態字序號
    * @param [in] udpNum UDP自定義狀態字序號，默認47
    * @return 錯誤碼
    */
    errno_t SetWeldWfsFeedbackUdpNum(int udpNum);

獲取"送絲速度"當前值
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    /**
    * @brief 獲取"送絲速度"當前值
    * @param [in] io_type 0-IO；1-UDP；2-modbusTCP
    * @param [out] weldWfsFdbk 當前送絲速度
    * @return 錯誤碼
    */
    errno_t GetWeldWfsFeedback(int io_type, double& weldWfsFdbk);

焊機反饋打印代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c++
    :linenos:

    int TestWeldFeedback()
    {
        ROBOT_STATE_PKG pkg = {};
        FRRobot robot;
        robot.LoggerInit();
        robot.SetLoggerLevel(1);
        robot.SetReConnectParam(true, 300000, 500);
        robot.AddRobotRealtimeState(RobotState::WeldVoltage);
        robot.AddRobotRealtimeState(RobotState::WeldCurrent);
        int rtn = robot.RPC("192.168.58.2");
        if (rtn != 0)
        {
            return -1;
        }
        rtn = robot.SetWeldType(0);                 // 0-電弧焊；1-激光焊
        printf("SetWeldType(電弧焊): %d\n", rtn);
        rtn = robot.SetWeldCompany(104);            // 104-米勒
        printf("SetWeldCompany(米勒): %d\n", rtn);
        rtn = robot.ExtDevLoadUDPDriver();          // 建立機器人 UDP 外設通信
        printf("ExtDevLoadUDPDriver: %d\n", rtn);
        rtn = robot.SetWeldSynStateExtDINum(0);     // 設置協同狀態的DI
        printf("SetWeldSynStateExtDINum: %d\n", rtn);
        rtn = robot.SetWeldWfsFeedbackUdpNum(47);   // 設置送絲速度反饋的UDP狀態字序號
        printf("SetWeldWfsFeedbackUdpNum(47): %d\n", rtn);
        robot.Sleep(3000);
        int count = 1800;
        for (int i = 0; i < count; i++)
        {
            int stateRtn = robot.GetRobotRealTimeState(&pkg);
            double wfs = 0.0;
            int wfsRtn = robot.GetWeldWfsFeedback(1, wfs);      // io_type=1 UDP
            int synState = -1;
            int synRtn = robot.GetWeldSynState(1, synState);    // io_type=1 UDP
            int mainCode = 0;
            int subCode = 0;
            int errRtn = robot.GetRobotErrorCode(&mainCode, &subCode);
            printf("[%d] 電壓=%.2fV 電流=%.2fA 送絲速度=%.2f(rtn=%d) 協同=%d(rtn=%d) 主故障=%d 子故障=%d(rtn=%d) 狀態rtn=%d\n",
                i, pkg.weldVoltage, pkg.weldCurrent, wfs, wfsRtn, synState, synRtn, mainCode, subCode, errRtn, stateRtn);
            robot.Sleep(500);
        }
        robot.Sleep(1000);
        robot.CloseRPC();
        robot.Sleep(1000);
    }    