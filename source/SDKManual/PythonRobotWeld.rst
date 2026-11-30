焊接
======================

.. toctree:: 
    :maxdepth: 5
    
設置焊接工藝曲線參數
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingSetProcessParam(id, startCurrent, startVoltage, startTime, weldCurrent, weldVoltage, endCurrent, endVoltage, endTime)``"
    "描述", "設置焊接工藝曲線參數"
    "必選參數", "
    - ``id``： 焊接工藝編號(1-99)
    - ``startCurrent``： 起弧電流(A)
    - ``startVoltage``：startVoltage 起弧電壓(V)
    - ``startTime``：startTime 起弧時間(ms)
    - ``weldCurrent``：weldCurrent 焊接電流(A)
    - ``weldVoltage``：weldVoltage 焊接電壓(V)
    - ``endCurrent``：endCurrent 收弧電流(A)
    - ``endVoltage``：endVoltage 收弧電壓(V)
    - ``endTime``：endTime 收弧時間(ms)
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

獲取焊接工藝曲線參數
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingGetProcessParam(id)``"
    "描述", "獲取焊接工藝曲線參數"
    "必選參數", "
    - ``id``： 焊接工藝編號(1-99)
    "
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``startCurrent``：起弧電流(A)
    - ``startVoltage``： 起弧電壓(V)
    - ``startTime``：起弧時間(ms)
    - ``weldCurrent``：焊接電流(A)
    - ``weldVoltage``：焊接電壓(V)
    - ``endCurrent``：收弧電流(A)
    - ``endVoltage``：收弧電壓(V)
    - ``endTime``：收弧時間(ms)
    " 

設置焊接電流與輸出模擬量對應關係
++++++++++++++++++++++++++++++++++
.. versionchanged:: python SDK-v2.0.5
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingSetCurrentRelation(currentMin, currentMax, outputVoltageMin, outputVoltageMax)``"
    "描述", "設置焊接電流與輸出模擬量對應關係"
    "必選參數", "- ``currentMin``： 焊接電流-模擬量輸出線性關係左側點電流值(A)
    - ``currentMax``：  焊接電流-模擬量輸出線性關係右側點電流值(A)
    - ``outputVoltageMin``： 焊接電流-模擬量輸出線性關係左側點模擬量輸出電壓值(V)
    - ``outputVoltageMax``：焊接電流-模擬量輸出線性關係右側點模擬量輸出電壓值(V)
    - ``AOIndex``：焊接電流模擬量輸出端口"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

設置焊接電壓與輸出模擬量對應關係
++++++++++++++++++++++++++++++++++
.. versionchanged:: python SDK-v2.0.5
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingSetVoltageRelation(weldVoltageMin, weldVoltageMax, outputVoltageMin, outputVoltageMax)``"
    "描述", "設置焊接電壓與輸出模擬量對應關係"
    "必選參數", "- ``weldVoltageMin``： 焊接電壓-模擬量輸出線性關係左側點焊接電壓值(A)
    - ``weldVoltageMax``：  焊接電壓-模擬量輸出線性關係右側點焊接電壓值(A)
    - ``outputVoltageMin``： 焊接電壓-模擬量輸出線性關係左側點模擬量輸出電壓值(V)
    - ``outputVoltageMax``：焊接電壓-模擬量輸出線性關係右側點模擬量輸出電壓值(V)
    - ``AOIndex``：焊接電壓模擬量輸出端口"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

獲取焊接電流與輸出模擬量對應關係
++++++++++++++++++++++++++++++++++
.. versionchanged:: python SDK-v2.0.5
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingGetCurrentRelation()``"
    "描述", "獲取焊接電流與輸出模擬量對應關係"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``currentMin``：焊接電流-模擬量輸出線性關係左側點電流值(A)
    - ``currentMax``：焊接電流-模擬量輸出線性關係右側點電流值(A)
    - ``outputVoltageMin``：焊接電流-模擬量輸出線性關係左側點模擬量輸出電壓值(V)
    - ``outputVoltageMax``：焊接電流-模擬量輸出線性關係右側點模擬量輸出電壓值(V)
    - ``AOIndex``：焊接電壓模擬量輸出端口"

獲取焊接電壓與輸出模擬量對應關係
++++++++++++++++++++++++++++++++++
.. versionchanged:: python SDK-v2.0.5
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingGetVoltageRelation()``"
    "描述", "獲取焊接電壓與輸出模擬量對應關係"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``weldVoltageMin``: 焊接電壓-模擬量輸出線性關係左側點焊接電壓值(V)
    - ``weldVoltageMax``: 焊接電壓-模擬量輸出線性關係右側點焊接電壓值(V)
    - ``outputVoltageMin``: 焊接電壓-模擬量輸出線性關係左側點模擬量輸出電壓值(V)
    - ``outputVoltageMax``: 焊接電流-模擬量輸出線性關係右側點模擬量輸出電壓值(V)
    - ``AOIndex``：焊接電壓模擬量輸出端口"

設置焊接電流
++++++++++++++++++++++++++++++++++
.. versionchanged:: python SDK-v2.0.5
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingSetCurrent(ioType, current, AOIndex, blend)``"
    "描述", "設置焊接電流"
    "必選參數", "- ``ioType``： 類型 0-控制器IO； 1-擴展IO
    - ``current``： 焊接電流值(A)
    - ``AOIndex``： 焊接電流控制箱模擬量輸出端口(0-1)
    - ``blend``：是否平滑 0-不平滑，1-平滑"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

設置焊接電壓
++++++++++++++++++++++++++++++++++
.. versionchanged:: python SDK-v2.0.5
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingSetVoltage(ioType, voltage, AOIndex, blend)``"
    "描述", "設置焊接電壓"
    "必選參數", "- ``ioType``： 類型 0-控制器IO； 1-擴展IO
    - ``voltage``： 焊接電壓值(V)
    - ``AOIndex``： 焊接電流控制箱模擬量輸出端口(0-1)
    - ``blend``：是否平滑 0-不平滑，1-平滑"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

設置擺動參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeaveSetPara(weaveNum, weaveType, weaveFrequency, weaveIncStayTime, weaveRange, weaveLeftRange, weaveRightRange, additionalStayTime, weaveLeftStayTime, weaveRightStayTime, weaveCircleRadio, weaveStationary, weaveYawAngle, weaveRotAngle, weavePendulumLength, weavePendulumAngle)``"
    "描述", "設置擺動參數"
    "必選參數", "- ``weaveNum``： 擺焊參數配置編號
    - ``weaveType``： 擺動類型 0-平面三角波擺動；1-垂直L型三角波擺動；2-順時針圓形擺動；3-逆時針圓形擺動；4-平面正弦波擺動；5-垂直L型正弦波擺動；6-垂直三角波擺動；7-垂直正弦波擺動
    - ``weaveFrequency``： 擺動頻率(Hz)
    - ``weaveIncStayTime``： 等待模式 0-週期不包含等待時間；1-週期包含等待時間必選參數
    - ``weaveRange``： 擺動幅度(mm)
    - ``weaveLeftRange``： 垂直三角擺動左弦長度(mm)
    - ``weaveRightRange``： 垂直三角擺動右弦長度(mm)
    - ``additionalStayTime``： 垂直三角擺動垂三角點停留時間(mm)
    - ``weaveLeftStayTime``： 擺動左停留時間(ms)
    - ``weaveRightStayTime``：  擺動右停留時間(ms)
    - ``weaveCircleRadio``： 圓形擺動-回調比率(0-100%)
    - ``weaveStationary``： 擺動位置等待，0-等待時間內位置繼續移動；1-等待時間內位置靜止"
    "默認參數", "
    - ``weaveYawAngle``： 擺動方向方位角（繞擺動Z軸旋轉），單位°,默認0
    - ``weaveRotAngle``： 擺動方向方位角（繞擺動X軸旋轉），單位°,默認0
    - ``weavePendulumLength``： 搖槍擺動的擺長，單位mm，默認0
    - ``weavePendulumAngle``： 搖槍擺動的擺角，單位°，默認0"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

設置焊接參數代碼示例
++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    import time
    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')
    robot.WeldingSetProcessParam(1, 177, 27, 1000, 178, 28, 176, 26, 1000)
    robot.WeldingSetProcessParam(2, 188, 28, 555, 199, 29, 133, 23, 333)
    start_current = 0
    start_voltage = 0
    start_time = 0
    weld_current = 0
    weld_voltage = 0
    end_current = 0
    end_voltage = 0
    end_time = 0
    error, start_current, start_voltage, start_time, weld_current, weld_voltage, end_current,end_voltage, end_time = robot.WeldingGetProcessParam(1)
    print(f"the Num 1 process param is {start_current} {start_voltage} {start_time} {weld_current} {weld_voltage} {end_current} {end_voltage} {end_time}")
    error, start_current, start_voltage, start_time, weld_current, weld_voltage, end_current,end_voltage, end_time = robot.WeldingGetProcessParam(2)
    print(f"the Num 2 process param is {start_current} {start_voltage} {start_time} {weld_current} {weld_voltage} {end_current} {end_voltage} {end_time}")
    rtn = robot.WeldingSetCurrentRelation(0, 400, 0, 10, 0)
    print(f"WeldingSetCurrentRelation rtn is: {rtn}")
    rtn = robot.WeldingSetVoltageRelation(0, 40, 0, 10, 1)
    print(f"WeldingSetVoltageRelation rtn is: {rtn}")
    current_min = 0
    current_max = 0
    vol_min = 0
    vol_max = 0
    output_vmin = 0
    output_vmax = 0
    cur_index = 0
    vol_index = 0
    rtn,current_min, current_max, output_vmin, output_vmax, cur_index = robot.WeldingGetCurrentRelation()
    print(f"WeldingGetCurrentRelation rtn is: {rtn}")
    print(f"current min {current_min} current max {current_max} output vol min {output_vmin} output vol max {output_vmax}")
    rtn,vol_min, vol_max, output_vmin, output_vmax, vol_index = robot.WeldingGetVoltageRelation()
    print(f"WeldingGetVoltageRelation rtn is: {rtn}")
    print(f"vol min {vol_min} vol max {vol_max} output vol min {output_vmin} output vol max {output_vmax}")
    rtn = robot.WeldingSetCurrent(1, 100, 0, 0)
    print(f"WeldingSetCurrent rtn is: {rtn}")
    time.sleep(3)
    rtn = robot.WeldingSetVoltage(1, 10, 0, 0)
    print(f"WeldingSetVoltage rtn is: {rtn}")
    rtn = robot.WeaveSetPara(0, 0, 2.000000, 0, 10.000000, 0.000000, 0.000000, 0, 0, 0, 0, 0,0.0, 60.000000)
    print(f"rtn is: {rtn}")
    robot.WeaveOnlineSetPara(0, 0, 1, 0, 20, 0, 0, 0, 0)
    rtn = robot.WeldingSetCheckArcInterruptionParam(1, 200)
    print(f"WeldingSetCheckArcInterruptionParam {rtn}")
    rtn = robot.WeldingSetReWeldAfterBreakOffParam(1, 5.7, 98.2, 0)
    print(f"WeldingSetReWeldAfterBreakOffParam {rtn}")
    enable = 0
    length = 0
    velocity = 0
    move_type = 0
    check_enable = 0
    arc_interrupt_time_length = 0
    rtn,check_enable, arc_interrupt_time_length = robot.WeldingGetCheckArcInterruptionParam()
    print(f"WeldingGetCheckArcInterruptionParam checkEnable {check_enable} arcInterruptTimeLength {arc_interrupt_time_length}")
    rtn,enable, length, velocity, move_type = robot.WeldingGetReWeldAfterBreakOffParam()
    print(f"WeldingGetReWeldAfterBreakOffParam enable = {enable}, length = {length}, velocity = {velocity}, moveType = {move_type}")
    robot.SetWeldMachineCtrlModeExtDoNum(17)
    for i in range(5):
        robot.SetWeldMachineCtrlMode(0)
        time.sleep(1)
        robot.SetWeldMachineCtrlMode(1)
        time.sleep(1)
    robot.CloseRPC()

即時設置擺動參數
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.1
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeaveOnlineSetPara (weaveNum, weaveType, weaveFrequency, weaveIncStayTime, weaveRange, weaveLeftStayTime, weaveRightStayTime, weaveCircleRadio, weaveStationary)``"
    "描述", "即時設置擺動參數"
    "必選參數", "- ``weaveNum``： 擺焊參數配置編號
    - ``weaveType``： 擺動類型 0-平面三角波擺動；1-垂直L型三角波擺動；2-順時針圓形擺動；3-逆時針圓形擺動；4-平面正弦波擺動；5-垂直L型正弦波擺動；6-垂直三角波擺動；7-垂直正弦波擺動
    - ``weaveFrequency``： 擺動頻率(Hz)
    - ``weaveIncStayTime``： 等待模式 0-週期不包含等待時間；1-週期包含等待時間必選參數
    - ``weaveRange``： 擺動幅度(mm)
    - ``weaveLeftStayTime``： 擺動左停留時間(ms)
    - ``weaveRightStayTime``：  擺動右停留時間(ms)
    - ``weaveCircleRadio``： 圓形擺動-回調比率(0-100%)
    - ``weaveStationary``： 擺動位置等待，0-等待時間內位置繼續移動；1-等待時間內位置靜止"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

獲取機器人焊接電弧意外中斷檢測參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.8

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingGetCheckArcInterruptionParam()``"
    "描述", "獲取機器人焊接電弧意外中斷檢測參數"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode 
    - ``checkEnable``：是否使能檢測；0-不使能；1-使能
    - ``arcInterruptTimeLength``：電弧中斷確認時長(ms)"

設置機器人焊接電弧意外中斷檢測參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.8

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingSetCheckArcInterruptionParam(checkEnable, arcInterruptTimeLength)``"
    "描述", "設置機器人焊接電弧意外中斷檢測參數"
    "必選參數", "- ``checkEnable``：是否使能檢測；0-不使能；1-使能
    - ``arcInterruptTimeLength``：電弧中斷確認時長(ms)"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode "

獲取機器人焊接中斷恢復參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.8

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingGetReWeldAfterBreakOffParam()``"
    "描述", "獲取機器人焊接中斷恢復參數"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode 
    - ``enable``：是否使能焊接中斷恢復
    - ``length``：焊縫重疊距離(mm)
    - ``velocity``：機器人回到再起弧點速度百分比(0-100)
    - ``moveType``：機器人運動到再起弧點方式；0-LIN；1-PTP"

設置機器人焊接中斷恢復參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.8

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingSetReWeldAfterBreakOffParam(enable, length, velocity, moveType)``"
    "描述", "設置機器人焊接中斷恢復參數"
    "必選參數", "- ``enable``：是否使能焊接中斷恢復
    - ``length``：焊縫重疊距離(mm)
    - ``velocity``：機器人回到再起弧點速度百分比(0-100)
    - ``moveType``：機器人運動到再起弧點方式；0-LIN；1-PTP"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode "

設置焊機控制模式擴展DO端口
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldMachineCtrlModeExtDoNum(DONum)``"
    "描述", "設置焊機控制模式擴展DO端口"
    "必選參數", "- ``DONum``：焊機控制模式DO端口(0-127)"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

設置焊機控制模式
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldMachineCtrlMode(mode, ioType)``"
    "描述", "設置焊機控制模式"
    "必選參數", "
    - ``ioType``：控制類型；0-控制箱IO；1-數位通訊協定(UDP);2-數位通訊協定(ModbusTCP)
    - ``mode``：焊機控制模式;焊機控制模式;0-直流一元模式；1-脈衝一元模式；2-JOB模式；3-近控模式；4-分別模式；5-CC/CV模式；6-TIG；7-CMT,8-松下-有脈衝模式，9-松下-無脈衝模式"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

獲取焊機控制模式
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v3.9.8

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetWeldMachineCtrlMode(self)``"
    "描述", "獲取焊機控制模式"
    "必選參數", "
    - ``mode``：mode 焊機控制模式;0-直流一元模式；1-脈衝一元模式；2-JOB模式；3-近控模式；4-分別模式；5-CC/CV模式；6-TIG；7-CMT
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

獲取焊機控制模式代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v3.9.8

.. code-block:: python
    :linenos:

    from fairino import Robot
    import time

    def main():
        robot = Robot.RPC('192.168.58.2')
        time.sleep(0.5)  

        robot.WeldingSetProcessParam(1, 177, 27, 1000, 178, 28, 176, 26, 1000)
        robot.WeldingSetProcessParam(2, 188, 28, 555, 199, 29, 133, 23, 333)

        start_current = 0
        start_voltage = 0
        start_time = 0
        weld_current = 0
        weld_voltage = 0
        end_current = 0
        end_voltage = 0
        end_time = 0

        error, start_current, start_voltage, start_time, weld_current, weld_voltage, end_current,end_voltage, end_time = robot.WeldingGetProcessParam(1)
        print(f"the Num 1 process param is {start_current} {start_voltage} {start_time} {weld_current} {weld_voltage} {end_current} {end_voltage} {end_time}")

        error, start_current, start_voltage, start_time, weld_current, weld_voltage, end_current,end_voltage, end_time = robot.WeldingGetProcessParam(2)
        print(f"the Num 2 process param is {start_current} {start_voltage} {start_time} {weld_current} {weld_voltage} {end_current} {end_voltage} {end_time}")

        rtn = robot.WeldingSetCurrentRelation(0, 400, 0, 10, 0)
        print(f"WeldingSetCurrentRelation rtn is: {rtn}")

        rtn = robot.WeldingSetVoltageRelation(0, 40, 0, 10, 1)
        print(f"WeldingSetVoltageRelation rtn is: {rtn}")

        current_min = 0
        current_max = 0
        vol_min = 0
        vol_max = 0
        output_vmin = 0
        output_vmax = 0
        cur_index = 0
        vol_index = 0

        rtn,current_min, current_max, output_vmin, output_vmax, cur_index = robot.WeldingGetCurrentRelation()
        print(f"WeldingGetCurrentRelation rtn is: {rtn}")
        print(
            f"current min {current_min} current max {current_max} output vol min {output_vmin} output vol max {output_vmax}")

        rtn,vol_min, vol_max, output_vmin, output_vmax, vol_index = robot.WeldingGetVoltageRelation()
        print(f"WeldingGetVoltageRelation rtn is: {rtn}")
        print(f"vol min {vol_min} vol max {vol_max} output vol min {output_vmin} output vol max {output_vmax}")

        rtn = robot.WeldingSetCurrent(1, 100, 0, 0)
        print(f"WeldingSetCurrent rtn is: {rtn}")

        time.sleep(3)

        rtn = robot.WeldingSetVoltage(1, 10, 0, 0)
        print(f"WeldingSetVoltage rtn is: {rtn}")

        rtn = robot.WeaveSetPara(0, 0, 2.000000, 0, 10.000000, 0.000000, 0.000000, 0, 0, 0, 0, 0,0.0, 60.000000)
        print(f"rtn is: {rtn}")

        robot.WeaveOnlineSetPara(0, 0, 1, 0, 20, 0, 0, 0, 0)

        rtn = robot.WeldingSetCheckArcInterruptionParam(1, 200)
        print(f"WeldingSetCheckArcInterruptionParam {rtn}")

        rtn = robot.WeldingSetReWeldAfterBreakOffParam(1, 5.7, 98.2, 0)
        print(f"WeldingSetReWeldAfterBreakOffParam {rtn}")

        enable = 0
        length = 0
        velocity = 0
        move_type = 0
        check_enable = 0
        arc_interrupt_time_length = 0

        rtn,check_enable, arc_interrupt_time_length = robot.WeldingGetCheckArcInterruptionParam()
        print(
            f"WeldingGetCheckArcInterruptionParam checkEnable {check_enable} arcInterruptTimeLength {arc_interrupt_time_length}")

        rtn,enable, length, velocity, move_type = robot.WeldingGetReWeldAfterBreakOffParam()
        print(
            f"WeldingGetReWeldAfterBreakOffParam enable = {enable}, length = {length}, velocity = {velocity}, moveType = {move_type}")

        robot.SetWeldMachineCtrlModeExtDoNum(17)
        for i in range(5):
            robot.SetWeldMachineCtrlMode(0,1)
            error,getCtrlMode=robot.GetWeldMachineCtrlMode
            print(f"GetWeldMachineCtrlMode = {getCtrlMode}")
            time.sleep(1)
            robot.SetWeldMachineCtrlMode(1,1)
            error, getCtrlMode = robot.GetWeldMachineCtrlMode
            print(f"GetWeldMachineCtrlMode = {getCtrlMode}")
            time.sleep(1)

        robot.CloseRPC()

焊接開始
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.1

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``ARCStart(ioType, arcNum, timeout)``"
    "描述", "焊接開始"
    "必選參數", "- ``ioType``：io類型 0-控制器IO； 1-擴展IO
    - ``arcNum``： 焊機配置文件編號
    - ``timeout``： 起弧超時時間"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

焊接結束
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.1
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``ARCEnd(ioType, arcNum, timeout)``"
    "描述", "焊接結束"
    "必選參數", "- ``ioType``： 類型 0-控制器IO； 1-擴展IO
    - ``arcNum``： 焊機配置文件編號
    - ``timeout``： 起弧超時時間"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

擺動開始
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.1
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeaveStart(weaveNum)``"
    "描述", "擺動開始"
    "必選參數", "- ``weaveNum``： 類型 0-控制器IO； 1-擴展IO"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

擺動結束
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.1
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeaveEnd(weaveNum)``"
    "描述", "擺動結束"
    "必選參數", "- ``weaveNum``： 擺焊參數配置編號"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

正向送絲
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.1
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetForwardWireFeed(ioType, wireFeed)``"
    "描述", "正向送絲"
    "必選參數", "- ``ioType``： 0-控制器IO；1-擴展IO
    - ``wireFeed``： 送絲控制  0-停止送絲；1-送絲"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

反向送絲
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.1
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetReverseWireFeed(ioType, wireFeed)``"
    "描述", "反向送絲"
    "必選參數", "- ``ioType``： 0-控制器IO；1-擴展IO
    - ``wireFeed``： 送絲控制  0-停止送絲；1-送絲"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

送氣
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.1
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetAspirated(ioType, airControl)``"
    "描述", "送氣"
    "必選參數", "- ``ioType``： 0-控制器IO；1-擴展IO
    - ``airControl``： 送氣控制  0-停止送氣；1-送氣"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

設置機器人焊接中斷後恢復焊接
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.8

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingStartReWeldAfterBreakOff()``"
    "描述", "設置機器人焊接中斷後恢復焊接"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode "

設置機器人焊接中斷後退出焊接
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.8

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingAbortWeldAfterBreakOff()``"
    "描述", "設置機器人焊接中斷後退出焊接"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode "

機器人焊接控制代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')
    robot.SetForwardWireFeed(0, 1)
    time.sleep(1)
    robot.SetForwardWireFeed(0, 0)
    robot.SetReverseWireFeed(0, 1)
    time.sleep(1)
    robot.SetReverseWireFeed(0, 0)
    robot.SetAspirated(0, 1)
    time.sleep(1)
    robot.SetAspirated(0, 0)
    robot.WeldingSetCurrent(1, 230, 0, 0)
    robot.WeldingSetVoltage(1, 24, 0, 1)
    p1Desc = [228.879, -503.594, 453.984, -175.580, 8.293, 171.267]
    p1Joint = [102.700, -85.333, 90.518, -102.365, -83.932, 22.134]
    p2Desc = [-333.302, -435.580, 449.866, -174.997, 2.017, 109.815]
    p2Joint = [41.862, -85.333, 90.526, -100.587, -90.014, 22.135]
    exaxisPos = [0, 0, 0, 0]
    offdese = [0, 0, 0, 0, 0, 0]
    robot.MoveJ(joint_pos=p1Joint, tool=13, user=0)
    robot.ARCStart(1, 0, 10000)
    robot.WeaveStart(0)
    robot.MoveL(desc_pos=p2Desc, tool=13, user=0)
    robot.ARCEnd(1, 0, 10000)
    robot.WeaveEnd(0)
    robot.WeldingStartReWeldAfterBreakOff()
    robot.WeldingAbortWeldAfterBreakOff()
    robot.CloseRPC()

分段焊接啓動
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.1
    
.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SegmentWeldStart(startDesePos,  endDesePos, startJPos, endJPos, weldLength, noWeldLength, weldIOType, arcNum, weldTimeout, isWeave,weaveNum,tool,user,vel=20.0, acc=0.0, ovl=100.0, blendR=-1.0,exaxis_pos=[0.0, 0.0, 0.0, 0.0],  search=0, offset_flag=0, offset_pos=[0.0, 0.0, 0.0, 0.0, 0.0, 0.0])``"
    "描述", "分段焊接啓動"
    "必選參數", "- ``startDesePos``： 初始笛卡爾位姿，單位 [mm][°]
    - ``endDesePos``： 目標笛卡爾位姿，單位 [mm][°]
    - ``startJPos``：初始關節位置，單位 [°] 
    - ``endJPos``：目標關節位置，單位 [°]  
    - ``weldLength``：焊接長度，單位 [mm] 
    - ``noWeldLength``：非焊接長度，單位 [mm] 
    - ``weldIOType``：焊接IO類型(0-控制箱IO；1-擴展IO) arcNum 焊機配置文件編號 
    - ``timeout``：熄弧超時時間 
    - ``isWeave``：焊接 False-不焊接 
    - ``weaveNum``：擺焊參數配置編號 
    - ``tool``：工具號，[0~14]
    - ``user``：工件號，[0~14]"
    "默認參數", "- ``vel``：速度百分比，[0~100] 默認20.0
    - ``acc``：加速度[0~100] 暫不開放 默認0.0
    - ``ovl``：速度縮放因子，[0~100] 默認100.0
    - ``blendR``：[-1.0]-運動到位 (阻塞)，[0~1000]-平滑半徑 (非阻塞)，單位 [mm] 默認-1.0
    - ``exaxis_pos``：外部軸 1 位置 ~ 外部軸 4 位置 默認[0.0,0.0,0.0,0.0]
    - ``search``：[0]-不焊絲尋位，[1]-焊絲尋位
    - ``offset_flag``：[0]-不偏移，[1]-工件/基座標系下偏移，[2]-工具座標系下偏移 默認 0
    - ``offset_pos``：位姿偏移量，單位 [mm][°] 默認[0.0,0.0,0.0,0.0,0.0,0.0]"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode"

機器人段焊代碼示例
++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    import time
    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')
    robot.WeldingSetCurrent(1, 230, 0, 0)
    robot.WeldingSetVoltage(1, 24, 0, 1)
    p1Desc = [228.879, -503.594, 453.984, -175.580, 8.293, 171.267]
    p1Joint = [102.700, -85.333, 90.518, -102.365, -83.932, 22.134]
    p2Desc = [-333.302, -435.580, 449.866, -174.997, 2.017, 109.815]
    p2Joint = [41.862, -85.333, 90.526, -100.587, -90.014, 22.135]
    exaxisPos = [0, 0, 0, 0]
    offdese = [0, 0, 0, 0, 0, 0]
    rtn = robot.SegmentWeldStart(p1Desc, p2Desc, p1Joint, p2Joint, 20, 20, 0, 0, 5000, 0, 0, 0, 0)
    print(f"SegmentWeldStart rtn is {rtn}")
    robot.CloseRPC()

仿真擺動開始
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeaveStartSim(weaveNum)``"
    "描述", "仿真擺動開始"
    "必選參數", "- ``weaveNum``：擺動參數編號"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

仿真擺動結束
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeaveEndSim(weaveNum)``"
    "描述", "仿真擺動結束"
    "必選參數", "- ``weaveNum``：擺動參數編號"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

開始軌跡檢測預警(不運動)
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeaveInspectStart(weaveNum)``"
    "描述", "開始軌跡檢測預警(不運動)"
    "必選參數", "- ``weaveNum``：擺動參數編號"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

結束軌跡檢測預警(不運動)
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeaveInspectEnd(weaveNum)``"
    "描述", "結束軌跡檢測預警(不運動)"
    "必選參數", "- ``weaveNum``：擺動參數編號"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

擺動漸變開始
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.2

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeaveChangeStart(weaveChangeFlag, weaveNum, velStart, velEnd)``"
    "描述", "擺動漸變開始"
    "必選參數", "- ``weaveChangeFlag``：擺動編號 1-變擺動參數；2-變擺動參數+焊接速度
    - ``weaveNum``：擺動編號
    - ``velStart``：焊接開始速度，(cm/min)
    - ``velEnd``：焊接結束速度，(cm/min)"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode "

機器人擺動漸變焊接代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')
    p1Desc = [228.879, -503.594, 453.984, -175.580, 8.293, 171.267]
    p1Joint = [102.700, -85.333, 90.518, -102.365, -83.932, 22.134]
    p2Desc = [-333.302, -435.580, 449.866, -174.997, 2.017, 109.815]
    p2Joint = [41.862, -85.333, 90.526, -100.587, -90.014, 22.135]
    exaxisPos = [0, 0, 0, 0]
    offdese = [0, 0, 0, 0, 0, 0]
    robot.MoveJ(joint_pos= p1Joint,tool= 13,user= 0)
    robot.WeaveStartSim(0)
    robot.MoveL(desc_pos= p2Desc,tool= 13,user= 0)
    robot.WeaveEndSim(0)
    robot.MoveJ(joint_pos= p1Joint,tool= 13,user= 0)
    robot.WeaveInspectStart(0)
    robot.MoveL(desc_pos= p2Desc,tool= 13,user= 0,)
    robot.WeaveInspectEnd(0)
    robot.WeldingSetVoltage(1, 19, 0, 0)
    robot.WeldingSetCurrent(1, 190, 0, 0)
    robot.MoveL(desc_pos= p1Desc,tool= 1,user= 1,vel= 100,acc= 100,ovl= 50)
    robot.ARCStart(1, 0, 10000)
    robot.ArcWeldTraceControl(1, 0, 1, 0.06, 5, 5, 60, 1, 0.06, 5, 5, 80, 0, 0, 4, 1, 10, 0, 0)
    robot.WeaveStart(0)
    robot.WeaveChangeStart(1, 0, 50, 30)
    robot.MoveL(desc_pos= p2Desc,tool= 1,user= 1,vel= 100)
    robot.WeaveChangeEnd()
    robot.WeaveEnd(0)
    robot.ArcWeldTraceControl(0, 0, 1, 0.06, 5, 5, 60, 1, 0.06, 5, 5, 80, 0, 0, 4, 1, 10, 0, 0)
    robot.ARCEnd(1, 0, 10000)
    robot.CloseRPC()

擺動漸變結束
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.9-3.7.9

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeaveChangeEnd()``"
    "描述", "擺動漸變結束"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode "

擴展IO-配置焊機氣體檢測信號
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetAirControlExtDoNum(DONum)``"
    "描述", "擴展IO-配置焊機氣體檢測信號"
    "必選參數", "
    - ``DONum``：氣體檢測信號擴展DO編號
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

擴展IO-配置焊機起弧信號
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetArcStartExtDoNum(DONum)``"
    "描述", "擴展IO-配置焊機起弧信號"
    "必選參數", "
    - ``DONum``：氣體檢測信號擴展DO編號
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 
        
擴展IO-配置焊機反向送絲信號
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWireReverseFeedExtDoNum(DONum)``"
    "描述", "擴展IO-配置焊機反向送絲信號"
    "必選參數", "
    - ``DONum``：氣體檢測信號擴展DO編號
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 
        
擴展IO-配置焊機正向送絲信號
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWireForwardFeedExtDoNum(DONum)``"
    "描述", "擴展IO-配置焊機正向送絲信號"
    "必選參數", "
    - ``DONum``：氣體檢測信號擴展DO編號
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 
        
擴展IO-配置焊機起弧成功信號
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetArcDoneExtDiNum(DINum)``"
    "描述", "擴展IO-配置焊機起弧成功信號"
    "必選參數", "
    - ``DINum``：焊機準備信號擴展DI編號
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 
        
擴展IO-配置焊機準備信號
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetArcDoneExtDiNum(DINum)``"
    "描述", "擴展IO-配置焊機準備信號"
    "必選參數", "
    - ``DINum``：焊機準備信號擴展DI編號
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 
        
擴展IO-配置焊接中斷恢復信號
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetExtDIWeldBreakOffRecover(reWeldDINum, abortWeldDINum)``"
    "描述", "擴展IO-配置焊接中斷恢復信號"
    "必選參數", "
    - ``reWeldDINum``：焊接中斷後恢復焊接信號擴展DI編號
    - ``abortWeldDINum``：焊接中斷後退出焊接信號擴展DI編號
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

設置擴展IO焊接信號代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    import time
    import threading
    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')
    rtn = robot.SetArcStartExtDoNum(10)
    print(f"SetArcStartExtDoNum rtn is {rtn}")
    rtn = robot.SetAirControlExtDoNum(20)
    print(f"SetAirControlExtDoNum rtn is {rtn}")
    rtn = robot.SetWireForwardFeedExtDoNum(30)
    print(f"SetWireForwardFeedExtDoNum rtn is {rtn}")
    rtn = robot.SetWireReverseFeedExtDoNum(40)
    rtn = robot.SetWeldReadyExtDiNum(50)
    print(f"SetWeldReadyExtDiNum rtn is {rtn}")
    rtn = robot.SetArcDoneExtDiNum(60)
    print(f"SetArcDoneExtDiNum rtn is {rtn}")
    rtn = robot.SetExtDIWeldBreakOffRecover(70, 80)
    print(f"SetExtDIWeldBreakOffRecover rtn is {rtn}")
    rtn = robot.SetWireSearchExtDIONum(0, 1)
    print(f"SetWireSearchExtDIONum rtn is {rtn}")
    robot.CloseRPC()

獲取擴展DI功能配置
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-V3.9.8

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetExtDIConfig(self)``"
    "描述", "獲取擴展DI功能配置"
    "必選參數", "
    - ``DIConfig``：擴展DI輸入配置；DIConfig[0]-焊機準備擴展DI端口
    - ``DIConfig[1]``：起弧成功擴展DI端口
    - ``DIConfig[2]``：焊接中斷恢復擴展DI端口
    - ``DIConfig[3]``：焊接中斷退出擴展DI端口
    - ``DIConfig[4]``：焊絲尋位成功擴展DI端口
    - ``DIConfig[5]``：雷射焊機運行狀態擴展DI端口
    - ``DIConfig[6]``：雷射焊機故障狀態擴展DI端口
    - ``DIConfig[7-15]``：預留
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

獲取擴展DO功能配置
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-V3.9.8

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetExtDOConfig(self)``"
    "描述", "獲取擴展DO功能配置"
    "必選參數", "
    - ``DOConfig``：擴展DO輸入配置；DOConfig[0]-焊機起弧擴展DO端口
    - ``DOConfig[1]``：氣體檢測擴展DO端口
    - ``DOConfig[2]``：正向送絲擴展DO端口
    - ``DOConfig[3]``：反向送絲擴展DO端口
    - ``DOConfig[4]``：焊絲尋位擴展DO端口
    - ``DOConfig[5]``：焊機控制模式擴展DO端口
    - ``DOConfig[6]``：雷射焊機使能擴展DO端口
    - ``DOConfig[7]``：雷射焊機啟動(出光)擴展DO端口
    - ``DOConfig[8]``：雷射焊機復位擴展DO端口
    - ``DOConfig[9-15]``：預留
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

獲取擴展DI/DO代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-V3.9.8

.. code-block:: python
    :linenos:

    from fairino import Robot
    import time

    def main():
        robot = Robot.RPC('192.168.58.2')
        time.sleep(0.5)  

    rtn = robot.SetArcStartExtDoNum(10)
        print(f"SetArcStartExtDoNum rtn is {rtn}")

        rtn = robot.SetAirControlExtDoNum(20)
        print(f"SetAirControlExtDoNum rtn is {rtn}")

        rtn = robot.SetWireForwardFeedExtDoNum(30)
        print(f"SetWireForwardFeedExtDoNum rtn is {rtn}")

        rtn = robot.SetWireReverseFeedExtDoNum(40)
        print(f"SetWireReverseFeedExtDoNum rtn is {rtn}")

        rtn = robot.SetWeldReadyExtDiNum(50)
        print(f"SetWeldReadyExtDiNum rtn is {rtn}")

        rtn = robot.SetArcDoneExtDiNum(60)
        print(f"SetArcDoneExtDiNum rtn is {rtn}")

        rtn = robot.SetExtDIWeldBreakOffRecover(70, 80)
        print(f"SetExtDIWeldBreakOffRecover rtn is {rtn}")

        rtn = robot.SetWireSearchExtDIONum(0, 1)
        print(f"SetWireSearchExtDIONum rtn is {rtn}")

        rtn, DIConfig = robot.GetExtDIConfig()
        print(f"GetExtDIConfig rtn is {rtn}")
        print(f"welder ready {DIConfig[0]}")
        print(f"arc done {DIConfig[1]}")
        print(f"reweld start {DIConfig[2]}")
        print(f"abort reweld {DIConfig[3]}")
        print(f"wiresearch done {DIConfig[4]}")
        print(f"Laser welding State {DIConfig[5]}")
        print(f"laser welding error state {DIConfig[6]}")

        rtn, DOConfig = robot.GetExtDOConfig()
        print(f"GetExtDOConfig rtn is {rtn}")
        print(f"Arc Start {DOConfig[0]}")
        print(f"Air Test {DOConfig[1]}")
        print(f"Wire forward {DOConfig[2]}")
        print(f"Wire Inverse {DOConfig[3]}")
        print(f"wiresearch {DOConfig[4]}")
        print(f"Weld Mode {DOConfig[5]}")
        print(f"laser Enable {DOConfig[6]}")
        print(f"Laser On {DOConfig[7]}")
        print(f"Laser Reset Error {DOConfig[8]}")

        robot.CloseRPC()

電弧跟蹤控制
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.9-3.7.9

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``ArcWeldTraceControl(flag,delaytime, isLeftRight, klr, tStartLr, stepMaxLr, sumMaxLr, isUpLow, kud, tStartUd, stepMaxUd, sumMaxUd, axisSelect, referenceType, referSampleStartUd, referSampleCountUd, referenceCurrent, offsetType, offsetParameter)``"
    "描述", "電弧跟蹤控制"
    "必選參數", "- ``flag``： 開關，0-關；1-開
    - ``delayTime``：滯後時間，單位ms
    - ``isLeftRight``：左右偏差補償 0-關閉，1-開啓
    - ``klr``：左右調節係數(靈敏度)
    - ``tStartLr``：左右開始補償時間cyc
    - ``stepMaxLr``：左右每次最大補償量 mm
    - ``sumMaxLr``：左右總計最大補償量 mm
    - ``isUpLow``：上下偏差補償 0-關閉，1-開啓
    - ``kud``：上下調節係數(靈敏度)
    - ``tStartUd``：上下開始補償時間cyc
    - ``stepMaxUd``：上下每次最大補償量 mm
    - ``sumMaxUd``：上下總計最大補償量
    - ``axisSelect``：上下座標系選擇，0-擺動；1-工具；2-基座
    - ``referenceType``：上下基準電流設定方式，0-反饋；1-常數
    - ``referSampleStartUd``：上下基準電流採樣開始計數(反饋)，cyc
    - ``referSampleCountUd``：上下基準電流採樣循環計數(反饋)，cyc
    - ``referenceCurrent``：上下基準電流mA
    - ``offsetType``：偏置跟蹤類型，0-不偏置；1-採樣；2-百分比
    - ``offsetParameter``：偏置參數；採樣(偏置採樣開始時間，默認採一週期)；百分比(偏置百分比(-100 ~ 100))"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

電弧跟蹤AI通帶選擇
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``ArcWeldTraceExtAIChannelConfig(channel)``"
    "描述", "電弧跟蹤AI通帶選擇"
    "必選參數", "- ``channel``：電弧跟蹤AI通帶選擇,[0-3]"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

電弧追蹤 + 多層多道補償開啓
++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``ArcWeldTraceReplayStart()``"
    "描述", "電弧追蹤 + 多層多道補償開啓"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

電弧追蹤 + 多層多道補償關閉
++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``ArcWeldTraceReplayEnd()``"
    "描述", "電弧追蹤 + 多層多道補償關閉"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

偏移量座標變化-多層多道焊
++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``MultilayerOffsetTrsfToBase(pointo, pointX, pointZ, dx, dy, db)``"
    "描述", "偏移量座標變化-多層多道焊"
    "必選參數", "- ``pointo``：基準點笛卡爾位姿
    - ``pointX``：基準點X向偏移方向點笛卡爾位姿
    - ``pointZ``：基準點Z向偏移方向點笛卡爾位姿
    - ``dx``：x方向偏移量(mm)
    - ``dz``：z方向偏移量(mm)
    - ``dry``：繞y軸偏移量(°)"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode 
    - ``offset``：計算結果偏移量"

多層多道焊電弧跟蹤代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    import time
    import threading
    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')
    mulitilineorigin1_joint = [-24.090, -63.501, 84.288, -111.940, -93.426, 57.669]
    mulitilineorigin1_desc = [-677.559, 190.951, -1.205, 1.144, -41.482, -82.577]
    mulitilineX1_desc = [-677.556, 211.949, -1.206]
    mulitilineZ1_desc = [-677.564, 190.956, 19.817]
    mulitilinesafe_joint = [-25.734, -63.778, 81.502, -108.975, -93.392, 56.021]
    mulitilinesafe_desc = [-677.561, 211.950, 19.812, 1.144, -41.482, -82.577]
    mulitilineorigin2_joint = [-29.743, -75.623, 101.241, -116.354, -94.928, 55.735]
    mulitilineorigin2_desc = [-563.961, 215.359, -0.681, 2.845, -40.476, -87.443]
    mulitilineX2_desc = [-563.965, 220.355, -0.680]
    mulitilineZ2_desc = [-563.968, 215.362, 4.331]
    epos = [0, 0, 0, 0]
    offset = [0, 0, 0, 0, 0, 0]
    time.sleep(0.01)
    error = robot.MoveJ(joint_pos= mulitilinesafe_joint,tool= 13,user= 0,vel= 10)
    print(f"MoveJ return: {error}")
    error = robot.MoveL(desc_pos= mulitilineorigin1_desc,tool= 13,user= 0,vel= 10,speedPercent=100)
    print(f"MoveL return: {error}")
    error = robot.MoveJ(joint_pos= mulitilinesafe_joint,tool= 13,user= 0,vel= 10)
    print(f"MoveJ return: {error}")
    error = robot.MoveL(desc_pos= mulitilineorigin2_desc,tool= 13,user= 0,vel= 10,speedPercent=100)
    print(f"MoveL return: {error}")
    error = robot.MoveJ(joint_pos= mulitilinesafe_joint,tool= 13,user= 0,vel= 10)
    print(f"MoveJ return: {error}")
    error = robot.MoveL(desc_pos= mulitilineorigin1_desc,tool= 13,user= 0,vel= 10,speedPercent=100)
    print(f"MoveL return: {error}")
    error = robot.ARCStart(1, 0, 3000)
    print(f"ARCStart return: {error}")
    error = robot.WeaveStart(0)
    print(f"WeaveStart return: {error}")
    error = robot.ArcWeldTraceControl(1, 0, 1, 0.06, 5, 5, 50, 1, 0.06, 5, 5, 55, 0, 0, 4, 1, 10,0,0)
    print(f"ArcWeldTraceControl return: {error}")
    error = robot.MoveL(desc_pos= mulitilineorigin2_desc,tool= 13,user= 0,vel= 1,speedPercent=100)
    print(f"MoveL return: {error}")
    error = robot.ArcWeldTraceControl(0, 0, 1, 0.06, 5, 5, 50, 1, 0.06, 5, 5, 55, 0, 0, 4, 1, 10,0,0)
    print(f"ArcWeldTraceControl return: {error}")
    error = robot.WeaveEnd(0)
    print(f"WeaveEnd return: {error}")
    error = robot.ARCEnd(1, 0, 10000)
    print(f"ARCEnd return: {error}")
    error = robot.MoveJ(joint_pos= mulitilinesafe_joint,tool= 13,user= 0,vel= 10)
    print(f"MoveJ return: {error}")
    error,offset = robot.MultilayerOffsetTrsfToBase(mulitilineorigin1_desc[:3], mulitilineX1_desc, mulitilineZ1_desc, 10.0, 0.0, 0.0)
    print(f"MultilayerOffsetTrsfToBase return: {error}")
    error = robot.MoveL(desc_pos= mulitilineorigin1_desc,tool= 13,user= 0,vel= 10,speedPercent=100)
    print(f"MoveL return: {error}")
    error = robot.ARCStart(1, 0, 3000)
    print(f"ARCStart return: {error}")
    error, offset = robot.MultilayerOffsetTrsfToBase(mulitilineorigin2_desc[:3], mulitilineX2_desc, mulitilineZ2_desc, 10, 0, 0)
    print(f"MultilayerOffsetTrsfToBase return: {error}")
    error = robot.ArcWeldTraceReplayStart()
    print(f"ArcWeldTraceReplayStart return: {error}")
    error = robot.MoveL(desc_pos= mulitilineorigin2_desc,tool= 13,user= 0,vel= 2,speedPercent=100)
    print(f"MoveL return: {error}")
    error = robot.ArcWeldTraceReplayEnd()
    print(f"ArcWeldTraceReplayEnd return: {error}")
    error = robot.ARCEnd(1, 0, 10000)
    print(f"ARCEnd return: {error}")
    error = robot.MoveJ(joint_pos= mulitilinesafe_joint,tool= 13,user= 0,vel= 10)
    print(f"MoveJ return: {error}")
    error, offset = robot.MultilayerOffsetTrsfToBase(mulitilineorigin1_desc[:3], mulitilineX1_desc, mulitilineZ1_desc, 0, 10, 0)
    print(f"MultilayerOffsetTrsfToBase return: {error}")
    error = robot.MoveL(desc_pos= mulitilineorigin1_desc,tool= 13,user= 0,vel= 10,speedPercent=100)
    print(f"MoveL return: {error}")
    error = robot.ARCStart(1, 0, 3000)
    print(f"ARCStart return: {error}")
    error, offset = robot.MultilayerOffsetTrsfToBase(mulitilineorigin2_desc[:3], mulitilineX2_desc, mulitilineZ2_desc, 0, 10, 0)
    error = robot.ArcWeldTraceReplayStart()
    print(f"ArcWeldTraceReplayStart return: {error}")
    error = robot.MoveL(desc_pos= mulitilineorigin2_desc,tool= 13,user= 0,vel= 2,speedPercent=100)
    print(f"MoveL return: {error}")
    error = robot.ArcWeldTraceReplayEnd()
    print(f"ArcWeldTraceReplayEnd return: {error}")
    error = robot.ARCEnd(1, 0, 3000)
    print(f"ARCEnd return: {error}")
    error = robot.MoveJ(joint_pos= mulitilinesafe_joint,tool= 13,user= 0,vel= 10)
    print(f"MoveJ return: {error}")
    robot.CloseRPC()

電弧跟蹤焊機電流反饋AI通道選擇
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.2

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``ArcWeldTraceAIChannelCurrent(channel)``"
    "描述", "電弧跟蹤焊機電流反饋AI通道選擇"
    "必選參數", "- ``channel``：通道；0-擴展AI0；1-擴展AI1；2-擴展AI2；3-擴展AI3；4-控制箱AI0；5-控制箱AI1"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

電弧跟蹤焊機電壓反饋AI通道選擇
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.2

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``ArcWeldTraceAIChannelVoltage(channel)``"
    "描述", "電弧跟蹤焊機電壓反饋AI通道選擇"
    "必選參數", "- ``channel``：通道；0-擴展AI0；1-擴展AI1；2-擴展AI2；3-擴展AI3；4-控制箱AI0；5-控制箱AI1"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

電弧跟蹤焊機電流反饋轉換參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.2

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``ArcWeldTraceCurrentPara(AILow, AIHigh, currentLow, currentHigh)``"
    "描述", "電弧跟蹤焊機電流反饋轉換參數"
    "必選參數", "無"
    "默認參數", "- ``AILow``：AI通道下限，默認值0V，範圍[0-10V]
    - ``AIHigh``：AI通道上限，默認值10V，範圍[0-10V]
    - ``currentLow``：AI通道下限對應焊機電流值，默認值0V，範圍[0-200V]
    - ``currentHigh``：AI通道上限對應焊機電流值，默認值100V，範圍[0-200V]"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

電弧跟蹤焊機電壓反饋轉換參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.2

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``ArcWeldTraceVoltagePara(AILow, AIHigh, voltageLow, voltageHigh)``"
    "描述", "電弧跟蹤焊機電壓反饋轉換參數"
    "必選參數", "無"
    "默認參數", "- ``AILow``：AI通道下限，默認值0V，範圍[0-10V]
    - ``AIHigh``：AI通道上限，默認值10V，範圍[0-10V]
    - ``voltageLow``：AI通道下限對應焊機電壓值，默認值0V，範圍[0-200V]
    - ``voltageHigh``：AI通道上限對應焊機電壓值，默認值100V，範圍[0-200V]"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

電弧跟蹤代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')

    safetydescPose = [-504.043,275.181,40.908,-28.002,-42.025,-14.044]
    safetyjointPos = [-39.078,-76.732,87.227,-99.47,-94.301,18.714]
    startdescPose = [-473.86,257.879,-20.849,-37.317,-42.021,2.543]
    startjointPos = [-43.487,-76.526,95.568,-104.445,-89.356,3.72]
    enddescPose = [-499.844,141.225,7.72,-34.856,-40.17,13.13]
    endjointPos = [-31.305,-82.998,99.401,-104.426,-89.35,3.696]
    exaxisPos = [0, 0, 0, 0]
    offdese = [0, 0, 0, 0, 0, 0]
    robot.MoveJ(joint_pos=safetyjointPos, tool=1, user=0, vel=20, acc=100)
    robot.WeldingSetCurrentRelation(0, 495, 1, 10, 0)
    robot.WeldingSetVoltageRelation(10, 45, 1, 10, 1)
    robot.WeldingSetVoltage(0, 25, 1, 0)  # ----設置電壓
    robot.WeldingSetCurrent(0, 260, 0, 0)  # ----設置電流
    rtn = robot.ArcWeldTraceAIChannelCurrent(4)
    print("ArcWeldTraceAIChannelCurrent rtn is", rtn)
    rtn = robot.ArcWeldTraceAIChannelVoltage(5)
    print("ArcWeldTraceAIChannelVoltage rtn is", rtn)
    rtn = robot.ArcWeldTraceCurrentPara(0, 5, 0, 500)
    print("ArcWeldTraceCurrentPara rtn is", rtn)
    rtn = robot.ArcWeldTraceVoltagePara(1.018, 10, 0, 50)
    print("ArcWeldTraceVoltagePara rtn is", rtn)
    robot.MoveJ(joint_pos=startjointPos, tool=1, user=0, vel=20, acc=100)
    robot.ArcWeldTraceControl(1, 0, 1, 0.08, 5, 5, 300, 1, 0.06, 4, 4, 300, 1, 0, 4, 1, 10, 0, 0)
    robot.ARCStart(0, 0, 10000)
    robot.WeaveStart(0)
    robot.MoveL(desc_pos=enddescPose, tool=1, user=0, vel=100, ovl= 2, acc=100)
    robot.ARCEnd(0, 0, 10000)
    robot.WeaveEnd(0)
    robot.ArcWeldTraceControl(0, 0, 1, 0.08, 5, 5, 300, 1, 0.06, 4, 4, 300, 1, 0, 4, 1, 10, 0, 0)
    robot.MoveJ(joint_pos=safetyjointPos, tool=1, user=0, vel=20, acc=100)

設置焊絲尋位擴展IO端口
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWireSearchExtDIONum(searchDoneDINum, searchStartDONum)``"
    "描述", "設置焊絲尋位擴展IO端口"
    "必選參數", "- ``searchDoneDINum``：焊絲尋位成功DO端口(0-127)
    - ``searchStartDONum``：焊絲尋位啓停控制DO端口(0-127)"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

代碼示例
++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    import time
    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')
    toolCoord = [0, 0, 200, 0, 0, 0]
    robot.SetToolCoord(1, toolCoord, 0, 0, 1, 0)
    wobjCoord = [0, 0, 0, 0, 0, 0]
    robot.SetWObjCoord(1, wobjCoord, 0)
    robot.ExtDevSetUDPComParam("192.168.58.88", 2021, 2, 50, 5, 50, 1, 50, 10)
    robot.ExtDevLoadUDPDriver()
    robot.SetWireSearchExtDIONum(0, 0)
    exaxisPos = [0, 0, 0, 0]
    offdese = [0, 0, 0, 0, 0, 0]
    descStart = [216.543, 445.175, 93.465, 179.683, 1.757, -112.641]
    jointStart = [-128.345, -86.660, 114.679, -119.625, -89.219, 74.303]
    descEnd = [111.143, 523.384, 87.659, 179.703, 1.835, -97.750]
    jointEnd = [-113.454, -81.060, 109.328, -119.954, -89.218, 74.302]
    error = robot.MoveL(desc_pos=descStart,tool= 1,user= 1,vel= 100)
    print(f"MoveL return: {error}")
    error = robot.MoveL(desc_pos=descEnd,tool= 1,user= 1,vel= 100)
    print(f"MoveL return: {error}")
    descREF0A = [142.135, 367.604, 86.523, 179.728, 1.922, -111.089]
    jointREF0A = [-126.794, -100.834, 128.922, -119.864, -89.218, 74.302]
    descREF0B = [254.633, 463.125, 72.604, 179.845, 2.341, -114.704]
    jointREF0B = [-130.413, -81.093, 112.044, -123.163, -89.217, 74.303]
    descREF1A = [92.556, 485.259, 47.476, -179.932, 3.130, -97.512]
    jointREF1A = [-113.231, -83.815, 119.877, -129.092, -89.217, 74.303]
    descREF1B = [203.103, 583.836, 63.909, 179.991, 2.854, -103.372]
    jointREF1B = [-119.088, -69.676, 98.692, -121.761, -89.219, 74.303]
    error = robot.WireSearchStart(0, 10, 100, 0, 10, 100, 0)
    print(f"WireSearchStart return: {error}")
    error = robot.MoveL(desc_pos=descREF0A,tool= 1,user= 1,vel= 100)
    print(f"MoveL return: {error}")
    error = robot.MoveL(desc_pos=descREF0B,tool= 1,user= 1,vel= 100,search=1)
    print(f"MoveL return: {error}")
    error = robot.WireSearchWait("REF0")
    print(f"WireSearchWait return: {error}")
    error = robot.WireSearchEnd(0, 10, 100, 0, 10, 100, 0)
    print(f"WireSearchEnd return: {error}")
    error = robot.WireSearchStart(0, 10, 100, 0, 10, 100, 0)
    print(f"WireSearchStart return: {error}")
    error = robot.MoveL(desc_pos= descREF1A,tool= 1,user= 1,vel= 100)
    print(f"MoveL return: {error}")
    error = robot.MoveL(desc_pos= descREF1B,tool= 1,user= 1,vel= 100,search=1)
    print(f"MoveL return: {error}")
    error = robot.WireSearchWait("REF1")
    print(f"WireSearchWait return: {error}")
    error = robot.WireSearchEnd(0, 10, 100, 0, 10, 100, 0)
    error = robot.WireSearchStart(0, 10, 100, 0, 10, 100, 0)
    print(f"WireSearchStart return: {error}")
    error = robot.MoveL(desc_pos= descREF0A,tool= 1,user= 1,vel= 100)
    print(f"MoveL return: {error}")
    error = robot.MoveL(desc_pos= descREF0B,tool= 1,user= 1,vel= 100,search=1)
    print(f"MoveL return: {error}")
    error = robot.WireSearchWait("RES0")
    print(f"WireSearchWait return: {error}")
    error = robot.WireSearchEnd(0, 10, 100, 0, 10, 100, 0)
    print(f"WireSearchEnd return: {error}")
    error = robot.WireSearchStart(0, 10, 100, 0, 10, 100, 0)
    print(f"WireSearchStart return: {error}")
    error = robot.MoveL(desc_pos= descREF1A,tool= 1,user= 1,vel= 100)
    print(f"MoveL return: {error}")
    error = robot.MoveL(desc_pos= descREF1B,tool= 1,user= 1,vel= 100,search=1)
    print(f"MoveL return: {error}")
    error = robot.WireSearchWait("RES1")
    print(f"WireSearchWait return: {error}")
    error = robot.WireSearchEnd(0, 10, 100, 0, 10, 100, 0)
    print(f"WireSearchEnd return: {error}")
    varNameRef = ["REF0", "REF1", "#", "#", "#", "#"]
    varNameRes = ["RES0", "RES1", "#", "#", "#", "#"]
    offectFlag = 0
    offectPos = [0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
    error, offectFlag, offectPos = robot.GetWireSearchOffset(0, 0, varNameRef, varNameRes)
    print(f"GetWireSearchOffset return: {error}")
    error = robot.PointsOffsetEnable(0, offectPos)
    print(f"PointsOffsetEnable return: {error}")
    error = robot.MoveL(desc_pos= descStart,tool= 1,user= 1,vel= 100)
    print(f"MoveL return: {error}")
    error = robot.MoveL(desc_pos= descEnd,tool= 1,user= 1,vel= 100,search=1)
    print(f"MoveL return: {error}")
    error = robot.PointsOffsetDisable()
    robot.CloseRPC()

焊絲尋位開始
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WireSearchStart(refPos,searchVel,searchDis,autoBackFlag,autoBackVel,autoBackDis,offectFlag)``"
    "描述", "焊絲尋位開始"
    "必選參數", "- ``refPos``： 1-基準點 0-接觸點
    - ``searchVel``： 尋位速度 %
    - ``searchDis``： 尋位距離 mm
    - ``autoBackFlag``： 自動返回標誌，0-不自動；-自動
    - ``autoBackVel``： 自動返回速度 %
    - ``autoBackDis``： 自動返回距離 mm
    - ``offectFlag``： 1-帶偏移量尋位；0-示教點尋位"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

焊絲尋位結束
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WireSearchEnd(refPos,searchVel,searchDis,autoBackFlag,autoBackVel,autoBackDis,offectFlag)``"
    "描述", "焊絲尋位結束"
    "必選參數", "- ``refPos``： 1-基準點 2-接觸點
    - ``searchVel``： 尋位速度 %
    - ``searchDis``： 尋位距離 mm
    - ``autoBackFlag``： 自動返回標誌，0-不自動；-自動
    - ``autoBackVel``： 自動返回速度 %
    - ``autoBackDis``： 自動返回距離 mm
    - ``offectFlag``： 1-帶偏移量尋位；2-示教點尋位"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

計算焊絲尋位偏移量
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetWireSearchOffset(seamType, method,varNameRef,varNameRes)``"
    "描述", "計算焊絲尋位偏移量"
    "必選參數", "- ``seamType``： 焊縫類型
    - ``method``： 計算方法
    - ``varNameRef``： 基準點1-6，“#”表示無點變量
    - ``varNameRes``： 接觸點1-6，“#”表示無點變量"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``offsetFlag``： 0-偏移量直接疊加到指令點；1-偏移量需要對指令點進行座標變換
    - ``offset``： 偏移位姿[x, y, z, a, b, c]"

等待焊絲尋位完成
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WireSearchWait(varname)``"
    "描述", "等待焊絲尋位完成"
    "必選參數", "- ``varName``： 接觸點名稱 “RES0” ~ “RES99”"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

焊絲尋位接觸點寫入數據庫
++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.0.5

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetPointToDatabase(varName,pos)``"
    "描述", "焊絲尋位接觸點寫入數據庫"
    "必選參數", "- ``varName``： 接觸點名稱 “RES0” ~ “RES99”
    - ``pos``：接觸點數據[x, y, x, a, b, c]"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

機器人焊絲尋位代碼示例
++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    import time
    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')
    toolCoord = [0, 0, 200, 0, 0, 0]
    robot.SetToolCoord(1, toolCoord, 0, 0, 1, 0)
    wobjCoord = [0, 0, 0, 0, 0, 0]
    robot.SetWObjCoord(1, wobjCoord, 0)
    exaxisPos = [0, 0, 0, 0]
    offdese = [0, 0, 0, 0, 0, 0]
    descStart = [216.543, 445.175, 93.465, 179.683, 1.757, -112.641]
    jointStart = [-128.345, -86.660, 114.679, -119.625, -89.219, 74.303]
    descEnd = [111.143, 523.384, 87.659, 179.703, 1.835, -97.750]
    jointEnd = [-113.454, -81.060, 109.328, -119.954, -89.218, 74.302]
    error = robot.MoveL(desc_pos=descStart,tool= 1,user= 1,vel= 100)
    print(f"MoveL return: {error}")
    error = robot.MoveL(desc_pos=descEnd,tool= 1,user= 1,vel= 100)
    print(f"MoveL return: {error}")
    descREF0A = [142.135, 367.604, 86.523, 179.728, 1.922, -111.089]
    jointREF0A = [-126.794, -100.834, 128.922, -119.864, -89.218, 74.302]
    descREF0B = [254.633, 463.125, 72.604, 179.845, 2.341, -114.704]
    jointREF0B = [-130.413, -81.093, 112.044, -123.163, -89.217, 74.303]
    descREF1A = [92.556, 485.259, 47.476, -179.932, 3.130, -97.512]
    jointREF1A = [-113.231, -83.815, 119.877, -129.092, -89.217, 74.303]
    descREF1B = [203.103, 583.836, 63.909, 179.991, 2.854, -103.372]
    jointREF1B = [-119.088, -69.676, 98.692, -121.761, -89.219, 74.303]
    error = robot.WireSearchStart(0, 10, 100, 0, 10, 100, 0)
    print(f"WireSearchStart return: {error}")
    error = robot.MoveL(desc_pos=descREF0A,tool= 1,user= 1,vel= 100)
    print(f"MoveL return: {error}")
    error = robot.MoveL(desc_pos=descREF0B,tool= 1,user= 1,vel= 100,search=1)
    print(f"MoveL return: {error}")
    error = robot.WireSearchWait("REF0")
    print(f"WireSearchWait return: {error}")
    error = robot.WireSearchEnd(0, 10, 100, 0, 10, 100, 0)
    print(f"WireSearchEnd return: {error}")
    error = robot.WireSearchStart(0, 10, 100, 0, 10, 100, 0)
    print(f"WireSearchStart return: {error}")
    error = robot.MoveL(desc_pos= descREF1A,tool= 1,user= 1,vel= 100)
    print(f"MoveL return: {error}")
    error = robot.MoveL(desc_pos= descREF1B,tool= 1,user= 1,vel= 100,search=1)
    print(f"MoveL return: {error}")
    error = robot.WireSearchWait("REF1")
    print(f"WireSearchWait return: {error}")
    error = robot.WireSearchEnd(0, 10, 100, 0, 10, 100, 0)
    error = robot.WireSearchStart(0, 10, 100, 0, 10, 100, 0)
    print(f"WireSearchStart return: {error}")
    error = robot.MoveL(desc_pos= descREF0A,tool= 1,user= 1,vel= 100)
    print(f"MoveL return: {error}")
    error = robot.MoveL(desc_pos= descREF0B,tool= 1,user= 1,vel= 100,search=1)
    print(f"MoveL return: {error}")
    error = robot.WireSearchWait("RES0")
    print(f"WireSearchWait return: {error}")
    error = robot.WireSearchEnd(0, 10, 100, 0, 10, 100, 0)
    print(f"WireSearchEnd return: {error}")
    error = robot.WireSearchStart(0, 10, 100, 0, 10, 100, 0)
    print(f"WireSearchStart return: {error}")
    error = robot.MoveL(desc_pos= descREF1A,tool= 1,user= 1,vel= 100)
    print(f"MoveL return: {error}")
    error = robot.MoveL(desc_pos= descREF1B,tool= 1,user= 1,vel= 100,search=1)
    print(f"MoveL return: {error}")
    error = robot.WireSearchWait("RES1")
    print(f"WireSearchWait return: {error}")
    error = robot.WireSearchEnd(0, 10, 100, 0, 10, 100, 0)
    print(f"WireSearchEnd return: {error}")
    varNameRef = ["REF0", "REF1", "#", "#", "#", "#"]
    varNameRes = ["RES0", "RES1", "#", "#", "#", "#"]
    offectFlag = 0
    offectPos = [0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
    error, offectFlag, offectPos = robot.GetWireSearchOffset(0, 0, varNameRef, varNameRes)
    print(f"GetWireSearchOffset return: {error}")
    error = robot.PointsOffsetEnable(0, offectPos)
    print(f"PointsOffsetEnable return: {error}")
    error = robot.MoveL(desc_pos= descStart,tool= 1,user= 1,vel= 100)
    print(f"MoveL return: {error}")
    error = robot.MoveL(desc_pos= descEnd,tool= 1,user= 1,vel= 100,search=1)
    print(f"MoveL return: {error}")
    error = robot.PointsOffsetDisable()
    robot.CloseRPC()

設置焊接電壓漸變開始
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.2

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingSetVoltageGradualChangeStart(IOType, voltageStart, voltageEnd, AOIndex, blend)``"
    "描述", "設置焊接電壓漸變開始"
    "必選參數", "- ``IOType``：控制類型；0-控制箱IO；1-數字通信協議(UDP);2-數字通信協議(ModbusTCP)
    - ``voltageStart``：起始焊接電壓(V)
    - ``voltageEnd``：終止焊接電壓(V)
    - ``AOIndex``：控制箱AO端口號(0-1)
    - ``blend``：是否平滑 0-不平滑；1-平滑"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

設置焊接電壓漸變結束
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.2

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingSetVoltageGradualChangeEnd()``"
    "描述", "設置焊接電壓漸變結束"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

設置焊接電流漸變開始
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.2

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingSetCurrentGradualChangeStart(IOType, currentStart, currentEnd, AOIndex, blend)``"
    "描述", "設置焊接電流漸變開始"
    "必選參數", "- ``IOType``：控制類型；0-控制箱IO；1-數字通信協議(UDP);2-數字通信協議(ModbusTCP)
    - ``currentStart``：起始焊接電流(A)
    - ``currentEnd``：終止焊接電流(A)
    - ``AOIndex``：控制箱AO端口號(0-1)
    - ``blend``：是否平滑 0-不平滑；1-平滑"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

設置焊接電流漸變結束
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.2

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``WeldingSetCurrentGradualChangeEnd()``"
    "描述", "設置焊接電流漸變結束"
    "必選參數", "無"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

機器人焊接電流電壓漸變代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')
    startdescPose = [-484.707, 276.996, -14.013, -37.657, -40.508, -1.548]
    startjointPos = [-45.421, -75.673, 93.627, -104.302, -87.938, 6.005]
    enddescPose = [-508.767, 137.109, -13.966, -37.639, -40.508, -1.559]
    endjointPos = [-32.768, -80.947, 100.254, -106.201, -87.201, 18.648]
    safedescPose = [-484.709, 294.436, 13.621, -37.660, -40.508, -1.545]
    safejointPos = [-46.604, -75.410, 89.109, -100.003, -88.012, 4.823]
    exaxisPos = [0, 0, 0, 0]
    offdese = [0, 0, 0, 0, 0, 0]
    robot.WeldingSetCurrentRelation(0, 495, 1, 10, 0)
    robot.WeldingSetVoltageRelation(10, 45, 1, 10, 1)
    robot.WeldingSetVoltage(0, 25, 1, 0)  # ----設置電壓
    robot.WeldingSetCurrent(0, 260, 0, 0)  # ----設置電流
    robot.MoveJ(joint_pos=safejointPos, tool=1, user=0, vel=5, acc=100)
    rtn = robot.WeldingSetCurrentGradualChangeStart(0, 260, 220, 0, 0)
    print("WeldingSetCurrentGradualChangeStart rtn is", rtn)
    rtn = robot.WeldingSetVoltageGradualChangeStart(0, 25, 22, 1, 0)
    print("WeldingSetVoltageGradualChangeStart rtn is", rtn)
    rtn = robot.ArcWeldTraceControl(1, 0, 1, 0.08, 5, 5, 300, 1, 0.06, 4, 4, 300, 1, 0, 4, 1, 10, 0, 0)
    print("ArcWeldTraceControl rtn is", rtn)
    robot.MoveJ(joint_pos=startjointPos, tool=1, user=0, vel=5, acc=100)
    robot.ARCStart(0, 0, 10000)
    robot.WeaveStart(0)
    robot.WeaveChangeStart(2, 1, 24, 36)
    robot.MoveL(desc_pos=enddescPose, tool=1, user=0, vel=100, ovl=2, acc=100)
    robot.ARCEnd(0, 0, 10000)
    robot.WeaveChangeEnd()
    robot.WeaveEnd(0)
    robot.ArcWeldTraceControl(0, 0, 1, 0.08, 5, 5, 300, 1, 0.06, 4, 4, 300, 1, 0, 4, 1, 10, 0, 0)
    robot.WeldingSetCurrentGradualChangeEnd()
    robot.WeldingSetVoltageGradualChangeEnd()

設置自定義擺動參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.6

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``CustomWeaveSetPara(id, pointNum, point, stayTime, frequency, incStayType, stationary)``"
    "描述", "設置自定義擺動參數"
    "必選參數", "- ``id``：自定義擺動編號：0-2
    - ``pointNum``：擺動點位個數 0-10
    - ``point``：移動端點數據x,y,z
    - ``stayTime``：擺動停留時間ms
    - ``frequency``：擺動頻率 Hz
    - ``incStayType``：等待模式：0-週期不包含等待時間；1-週期包含等待時間
    - ``stationary``：擺動位置等待：0-等待時間內繼續運動；1-等待時間內位置靜止"
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

獲取自定義擺動參數
+++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: python SDK-v2.1.6

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``CustomWeaveGetPara(id)``"
    "描述", "獲取自定義擺動參數"
    "必選參數", "- ``id``：自定義擺動編號：0-2"
    "默認參數", "無"
    "返回值", "- 錯誤碼 成功-0  失敗- errcode
    - ``pointNum``：擺動點位個數 0-10
    - ``point``：移動端點數據x,y,z
    - ``stayTime``：擺動停留時間ms
    - ``frequency``：擺動頻率 Hz
    - ``incStayType``：等待模式：0-週期不包含等待時間；1-週期包含等待時間
    - ``stationary``：擺動位置等待：0-等待時間內繼續運動；1-等待時間內位置靜止"

自定義擺動參數代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')
    point = [0.0] * 30
    point[0] = -3.0
    point[1] = -3.0
    point[2] = 0.0
    point[3] = -6.0
    point[4] = 0.0
    point[5] = 0.0
    point[6] = -3.0
    point[7] = 3.0
    point[8] = 0.0
    point[9] = 0.0
    point[10] = 0.0
    point[11] = 0.0
    stayTime = [0.0] * 10
    rtn = robot.CustomWeaveSetPara(2, 4, point, stayTime, 1.000, 0, 0)
    print(f"CustomWeaveSetPara rtn is {rtn}")
    time.sleep(1)
    pointNum = 0
    frequency = 0.0
    incStayType = 0
    stationary = 0
    rtn, pointNum, point, stayTime, frequency, incStayType, stationary = robot.CustomWeaveGetPara(2)
    print(f"pointNum is {pointNum}")
    for i in range(pointNum):
        print(f"point {i}, point x y z {point[i * 3 + 0]},{point[i * 3 + 1]},{point[i * 3 + 2]}")
    print(f"fre is {frequency}, stay is {incStayType},{stationary}")
    robot.WeaveSetPara(0, 9, 1.000000, 1, 5.000000, 6.000000, 5.000000, 50, 100, 100, 0, 1, 0.000000, 0.000000)
    desc_p1 = [-288.650, 367.807, 288.404, 0.000, -0.001, 0.001]
    desc_p2 = [-431.714, 367.815, 288.415, 0.001, 0.001, 0.000]
    desc_p3 = [-348.666, 427.798, 288.404, -0.000, -0.000, 0.001]
    j1 = [140.656, -84.560, -91.707, -93.734, 90.000, 50.655]
    j2 = [149.873, -98.298, -77.599, -94.103, 90.000, 59.873]
    j3 = [139.773, -96.173, -80.014, -93.814, 90.000, 49.772]
    epos = [0.0] * 4
    offset_pos = [0.0] * 6
    robot.MoveJ(joint_pos=j1, tool=3, user=0, vel=100)
    robot.WeaveStart(0)
    robot.Circle(desc_pos_p=desc_p3, tool_p=3, user_p=0, vel_p=50, desc_pos_t=desc_p2, tool_t=3, user_t=0, vel_t=50, oacc=10)
    robot.WeaveEnd(0)
    robot.MoveJ(joint_pos=j1, tool=3, user=0, vel=100)
    robot.WeaveStart(0)
    robot.MoveC(desc_pos_p=desc_p3, tool_p=3, user_p=0, vel_p=50, desc_pos_t=desc_p2, tool_t=3, user_t=0, vel_t=50)
    robot.WeaveEnd(0)
    robot.MoveJ(joint_pos=j1, tool=3, user=0, vel=100)
    robot.WeaveStart(0)
    robot.MoveL(desc_pos=desc_p2, tool=3, user=0, vel=100, ovl=10, speedPercent=100)
    robot.WeaveEnd(0)
    robot.CloseRPC()

雷射焊機參數配置
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetLaserWeldingParam(self, num, scanSpeed, scanWidth, peakPower, dutyCycle, Freq, io_type=1)``"
    "描述", "寫入雷射焊機10個工藝組中某一個的配置參數並配置給焊機"
    "必選參數", "
    - ``io_type``:通訊類型 0-IO 1-UDP
    - ``Num``:需要設置的組號（1~10）
    - ``scanSpeed``:掃描速度
    - ``scanWidth``:掃描寬度
    - ``peakPower``:峰值功率
    - ``dutyCycle``:佔空比
    - ``Freq``:頻率
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

設置雷射焊接開始停止
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetLaserWeldingStartEnd(self, status, io_type=1, max_waittime=10000)``"
    "描述", "設置雷射焊機開啟關閉"
    "必選參數", "
    - ``io_type``:通訊類型 0-IO 1-UDP
    - ``status``:控制字 0-收光 1-出光
    - ``max_waittime``:最大等待時間
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

雷射焊機使能去使能
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetLaserWeldingEnable(self, status, io_type=1)``"
    "描述", "雷射焊機使能去使能"
    "必選參數", "
    - ``io_type``:通訊類型 0-IO 1-UDP
    - ``status``:0-去使能 1-使能
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

雷射焊機故障復位
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``ResetLaserWeldingErr(self,status, io_type=1)``"
    "描述", "雷射焊機故障復位"
    "必選參數", "
    - ``io_type``:通訊類型 0-IO 1-UDP
    - ``status``:控制字 0-無效 1-故障復位
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

獲取雷射焊機運行狀態
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetLaserWeldingRunningState(self, io_type=1)``"
    "描述", "獲取雷射焊機運行狀態"
    "必選參數", "
    - ``io_type``:通訊類型 0-IO 1-UDP
    - ``status``:控制字 0-停機 1-運行
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

獲取雷射焊機故障狀態
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetLaserWeldingErrState(self, io_type=1)``"
    "描述", "獲取雷射焊機故障狀態"
    "必選參數", "
    - ``io_type``:通訊類型 0-IO 1-UDP
    - ``status``:0-無故障 1-存在故障
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

獲取雷射焊機配置參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetLaserWeldingParamTarget(self, num)``"
    "描述", "獲取雷射焊機10個工藝組中某一個的配置參數"
    "必選參數", "
    - ``Num``:需要設置的組號（1~10）
    - ``scanSpeed``:掃描速度
    - ``scanWidth``:掃描寬度
    - ``peakPower``:峰值功率
    - ``dutyCycle``:佔空比
    - ``Freq``:頻率
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

獲取當前雷射焊機生效的配置參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetLaserWeldingParamActual(self, io_type=1)``"
    "描述", "獲取當前雷射焊機生效的配置參數"
    "必選參數", "
    - ``io_type``:通訊類型 0-IO 1-UDP
    - ``scanSpeed``:掃描速度
    - ``scanWidth``:掃描寬度
    - ``peakPower``:峰值功率
    - ``dutyCycle``:佔空比
    - ``Freq``:頻率
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

配置雷射焊機擴展IO使能DO端口
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetLaserWeldingEnableExtDoNum(self, ctrlModeDONum)``"
    "描述", "配置雷射焊機擴展IO使能DO端口"
    "必選參數", "
    - ``ctrlModeDONum``:雷射焊機使能的擴展DO端口號
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

配置雷射焊機擴展IO啟動DO端口
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetLaserWeldingStartExtDoNum(self, ctrlModeDONum)``"
    "描述", "雷射焊機設置擴展IO，啟動的DO端口"
    "必選參數", "
    - ``ctrlModeDONum``:雷射焊機啟動（出光收光）的擴展DO端口號
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

配置雷射焊機擴展IO故障復位DO端口
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetLaserWeldingErrResetExtDoNum(self, ctrlModeDONum)``"
    "描述", "雷射焊機設置擴展IO，故障復位的DO端口"
    "必選參數", "
    - ``ctrlModeDONum``:雷射焊機故障復位的擴展DO端口號
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

配置雷射焊機擴展IO運行狀態（出光狀態）DI端口
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetLaserWeldingRunningStateExtDiNum(self, diNum)``"
    "描述", "配置雷射焊機擴展IO運行狀態（出光狀態）DI端口"
    "必選參數", "
    - ``diNum``:配置雷射焊機運行狀態（出光狀態）擴展DI端口
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

配置雷射焊機擴展IO故障狀態DI端口
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetLaserWeldingErrStateExtDiNum(self, diNum)``"
    "描述", "配置雷射焊機擴展IO故障狀態DI端口"
    "必選參數", "
    - ``diNum``:配置雷射焊機故障狀態 擴展DI端口
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"

雷射焊接代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: python
    :linenos: 

    from time import sleep
    from fairino import Robot
    import time

    # 與機器人控制器建立連接，連接成功返回一個機器人對象
    robot = Robot.RPC('192.168.58.2')

    def testLsaerWeld():
        robot.ExtDevLoadUDPDriver()
        time.sleep(1)

        robot.SetLaserWeldingParam(num = 3, scanSpeed = 2000, scanWidth = 3, peakPower = 1500, dutyCycle = 100, Freq = 1000, io_type=1)
        robot.SetLaserWeldingStartExtDoNum(ctrlModeDONum=1)

        robot.Mode(0)
        time.sleep(1)

        desc_pos1 = [-303.721, -206.960, 297.105, 152.209, 19.857, 109.166]
        desc_pos2 = [-301.575, -254.888, 284.786, 155.919, 26.946, 111.629]
        desc_safe = [-344.386, -280.830, 435.073, 173.835, 15.333, 124.931]
        jointPos1 = [9.827, -99.740, 120.088, -78.900, -77.241, -17.904]
        jointPos2 = [15.251, -96.456, 120.138, -84.664, -68.542, -17.843]
        jointSafe = [19.142, -98.078, 101.493, -83.078, -77.070, -17.794]

        error = robot.MoveL(desc_pos=desc_pos1,joint_pos=jointPos1, tool=1, user=0, vel=100, ovl= 2, acc=100)
        print("MoveL return:", error)
        robot.SetLaserWeldingStartEnd(1, io_type=1, max_waittime=10000)

        error = robot.MoveL(desc_pos=desc_pos2, joint_pos=jointPos2, tool=1, user=0, vel=100, ovl= 2, acc=100)
        print("MoveL return:", error)
        robot.SetLaserWeldingStartEnd(0, io_type=1, max_waittime=10000)

        error = robot.MoveL(desc_pos=desc_safe, joint_pos=jointSafe, tool=1, user=0, vel=100, ovl= 2, acc=100)
        print("MoveL return:", error)

        robot.Mode(1)
        time.sleep(1)

        # 關閉連接
        robot.CloseRPC()
        time.sleep(1)

    # 調用測試函數
    testLsaerWeld()

設置擺動結束回週期零點
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeaveBackCenterConfig(self, flag)``"
    "描述", "設置擺動結束回週期零點"
    "必選參數", "
    - ``flag``: 擺動結束是否回週期零點；0-不回週期零點；1-回週期零點
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"    

獲取擺動結束回週期零點參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetWeaveBackCenterConfig(self)``"
    "描述", "獲取擺動結束回週期零點參數"
    "必選參數", "
    - ``flag``: 擺動結束是否回週期零點；0-不回週期零點；1-回週期零點
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"   

擺動結束回週期零點代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: python
    :linenos: 

    from fairino import Robot
    import time

    def main():
        robot = Robot.RPC('192.168.58.2')
        time.sleep(0.5)  

        def callback(src_type, count, cmd_id, data_len, content):
            print(" cmd_id={} count={} data_len={} content={}".format(cmd_id, count, data_len, content))
            return 0

        robot.SetUDPCmdRpyCallback(callback)

        j1 = [9.000, -66.067, 67.706, -103.217, -90.151, 100.669]
        j2 = [-4.660, -107.973, 103.734, -76.214, -89.999, 90.886]
        j3 = [-36.762, -77.380, 91.364, -127.159, -90.024, 54.833]
        j4 = [-62.875, -89.460, 86.437, -77.030, -90.012, 31.539]

    
        desc_pos1 = [-654.129, -235.344, 246.543, 6.010, -11.535, -176.787]
        desc_pos2 = [-273.710, -100.871, 280.935, 5.692, 9.522, 179.512]
        desc_pos3 = [-566.093, 311.278, 215.008, -10.453, -17.486, -174.209]
        desc_pos4 = [-246.558, 328.240, 292.173, 13.912, 4.437, -179.067]

        offset_pos = [0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
        epos = [0.0, 0.0, 0.0, 0.0]

        tool = 2
        user = 0
        vel = 100.0
        acc = 100.0
        ovl = 20.0
        oacc = 100.0
        blendT = 0.0
        blendR = 0.0
        flag = 0
        search = 0
        blendMode = 0
        velAccMode = 0

        robot.SetSpeed(1)

        robot.WeaveEnd(0)

        rtn = robot.SetWeaveBackCenterConfig(1)
        print(f"SetWeaveBackCenterConfig rtn is {rtn}")

        rtn, weaveBackConfig = robot.GetWeaveBackCenterConfig()
        print(f"GetWeavebackCenterConfig {weaveBackConfig}")

        rtn = robot.MoveJ(joint_pos=j1, desc_pos=desc_pos1, tool=tool, user=user,
                        vel=vel, acc=acc, ovl=100.0, exaxis_pos=epos,
                        blendT=blendT, offset_flag=flag, offset_pos=offset_pos)
        print(f"MoveJ rtn is {rtn}")

        robot.WeaveStart(0)

        robot.NewSplineStart(0, 6000)

        rtn = robot.NewSplinePoint(joint_pos=j1, desc_pos=desc_pos1, tool=tool, user=user,lastFlag=0,
                                vel=vel, acc=acc, ovl=ovl, blendR=-1, config=0)
        print(f"NewSplinePoint 1 rtn is {rtn}")

        rtn = robot.NewSplinePoint(joint_pos=j2, desc_pos=desc_pos2, tool=tool, user=user,lastFlag=0,
                                vel=vel, acc=acc, ovl=ovl, blendR=-1, config=0)
        print(f"NewSplinePoint 2 rtn is {rtn}")

        rtn = robot.NewSplinePoint(joint_pos=j3, desc_pos=desc_pos3, tool=tool, user=user,lastFlag=0,
                                vel=vel, acc=acc, ovl=ovl, blendR=-1, config=0)
        print(f"NewSplinePoint 3 rtn is {rtn}")

        rtn = robot.NewSplinePoint(joint_pos=j4, desc_pos=desc_pos4, tool=tool, user=user,lastFlag=1,
                                vel=vel, acc=acc, ovl=ovl, blendR=-1, config=1)
        print(f"NewSplinePoint 4 rtn is {rtn}")

        robot.NewSplineEnd()

        robot.CloseRPC()


    if __name__ == "__main__":
        main()    

搖槍擺動參數設置代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: python
    :linenos:

    from fairino import Robot
    import time

    def main():
        # Establish connection with the robot controller
        robot = Robot.RPC('192.168.58.2')
        time.sleep(0.5)  # Wait for connection and data reception

        print("========== Weave with Swing Test ==========")

        # Joint positions
        j1 = [-72.561, -38.933, 92.047, -143.101, -90.000, 17.439]
        j2 = [-100.211, -44.358, 105.565, -151.192, -90.007, -10.211]

        # Cartesian poses
        desc_pos1 = [-300.008, 599.999, -199.999, -0.013, -0.004, 0.000]
        desc_pos2 = [-0.004, 599.977, -200.038, -0.017, -0.004, 0.000]

        offset_pos = [0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
        epos = [0.0, 0.0, 0.0, 0.0]

        tool = 1
        user = 0
        vel = 100.0
        acc = 100.0
        ovl = 100.0
        oacc = 100.0
        blendR = -1.0
        flag = 0
        search = 0
        blendMode = 0
        velAccMode = 0

        # Set speed to 5%
        robot.SetSpeed(5)

        # Set weave parameters
        rtn = robot.WeaveSetPara(0, 10, 1.000000, 0, 2.000000, 0.000000, 0.000000, 0, 50, 80, 0, 1, 0.000000, 0.000000, 20, 15)
        print(f"WeaveSetPara rtn is: {rtn}")

        # Move to start point
        rtn = robot.MoveJ(joint_pos=j1, desc_pos=desc_pos1, tool=tool, user=user,
                        vel=vel, acc=acc, ovl=ovl, exaxis_pos=epos,
                        blendT=-1.0, offset_flag=flag, offset_pos=offset_pos)
        print(f"movej errcode:{rtn}")

        # Start weaving
        robot.WeaveStart(0)

        # MoveL with weaving
        rtn = robot.MoveL(desc_pos=desc_pos2, tool=tool, user=user, joint_pos=j2,
                        vel=vel, acc=acc, ovl=ovl, blendR=blendR, blendMode=blendMode,
                        exaxis_pos=epos, search=search, offset_flag=flag, offset_pos=offset_pos,
                        oacc=oacc, config=-1, velAccParamMode=velAccMode)
        print(f"movel errcode:{rtn}")

        # End weaving
        robot.WeaveEnd(0)

        time.sleep(1)

        # Close connection
        robot.CloseRPC()
        time.sleep(1)

    if __name__ == "__main__":
        main()

設置運動實時偏移代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: python
    :linenos: 

    from fairino import Robot
    import time
    import threading
    import sys

    def cart_offset_pos(robot):
        """Background thread: read user input and set cartesian offset in real time"""
        while True:
            try:
                # Print prompt on a new line to avoid mixing with motion logs
                sys.stdout.write("\nPlease input offset y value: ")
                sys.stdout.flush()
                input_val = input()
                input_val = float(input_val)
                # Build offset pose with only y-axis offset
                offset_pos = [0.0, input_val, 0.0, 0.0, 0.0, 0.0]
                rtn = robot.SetCartOffsetRT(2, offset_pos)
                print(f"\nSetCartOffsetRT(2, y={input_val}) rtn is {rtn}")
            except ValueError:
                print("\nInvalid number!")


    def main():
        # Establish connection with the robot controller
        robot = Robot.RPC('192.168.58.2')
        time.sleep(0.5)  # Wait for connection and data reception

        # Start background thread for offset input
        th = threading.Thread(target=cart_offset_pos, args=(robot,))
        th.daemon = True
        th.start()

        # Define motion points
        j1 = [-72.561, -38.933, 92.047, -143.101, -90.000, 17.439]
        j2 = [-100.211, -44.358, 105.565, -151.192, -90.007, -10.211]
        d1 = [-300.008, 599.999, -199.999, -0.013, -0.004, 0.000]
        d2 = [-0.004, 599.977, -200.038, -0.017, -0.004, 0.000]

        ex = [0.0, 0.0, 0.0, 0.0]
        zeroOff = [0.0, 0.0, 0.0, 0.0, 0.0, 0.0]

        # Infinite loop: MoveL back and forth between two points
        while True:
            rtn = robot.MoveL(desc_pos=d1, tool=1, user=0, joint_pos=j1,
                            vel=100, acc=100, ovl=100, blendR=-1, blendMode=0,
                            exaxis_pos=ex, search=0, offset_flag=0, offset_pos=zeroOff,
                            oacc=100, config=0, velAccParamMode=0, overSpeedStrategy=0, speedPercent=10)
            print(f"\nMoveL j1->d1 rtn: {rtn}")

            rtn = robot.MoveL(desc_pos=d2, tool=1, user=0, joint_pos=j2,
                            vel=100, acc=100, ovl=100, blendR=-1, blendMode=0,
                            exaxis_pos=ex, search=0, offset_flag=0, offset_pos=zeroOff,
                            oacc=100, config=0, velAccParamMode=0, overSpeedStrategy=0, speedPercent=10)
            print(f"\nMoveL j2->d2 rtn: {rtn}")

        # Close connection (never reached due to infinite loop)
        robot.CloseRPC()


    if __name__ == "__main__":
        main()

設置焊接類型
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldType(self, type)``"
    "描述", "設置焊接類型"
    "必選參數", "
    - ``type``: 0-電弧焊；1-激光焊
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"   

設置焊機廠商
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldCompany(self, value)``"
    "描述", "設置焊機廠商"
    "必選參數", "
    - ``value``: 101-麥格米特；102-OTC；103-松下；104-米勒；1001-everlast激光焊
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"   

設置送絲速度
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldWFS(self, io_type, status)``"
    "描述", "設置送絲速度"
    "必選參數", "
    - ``io_type``: 0-IO；1-UDP；2-modbusTCP
    - ``status``: 送絲速度值
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"   

設置焊接弧長
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldArcLen(self, io_type, status)``"
    "描述", "設置焊接弧長"
    "必選參數", "
    - ``io_type``: 0-IO；1-UDP；2-modbusTCP
    - ``status``: 弧長
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"   

設置電弧控制值
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldArcCtrl(self, io_type, status)``"
    "描述", "設置電弧控制值"
    "必選參數", "
    - ``io_type``: 0-IO；1-UDP；2-modbusTCP
    - ``status``: 電弧控制值
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"  

設置程序槽號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldSlot(self, io_type, status)``"
    "描述", "設置程序槽號"
    "必選參數", "
    - ``io_type``: 0-IO；1-UDP；2-modbusTCP
    - ``status``: 程序槽號值
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"  

設置“禁止焊接”
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldDisable(self, io_type, status)``"
    "描述", "設置`禁止焊接`DO"
    "必選參數", "
    - ``io_type``: 0-IO；1-UDP；2-modbusTCP
    - ``status``: 0-關閉`禁止焊接`；1-開啟`禁止焊接`
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"  

設置送絲速度UDP自定義控制字序號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetweldWFSUdpNum(self, udpNum)``"
    "描述", "設置送絲速度UDP自定義控制字序號"
    "必選參數", "
    - ``udpNum``: UDP自定義控制字序號，默認44
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"  

設置弧長UDP自定義控制字序號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldArcLenUdpNum(self, udpNum)``"
    "描述", "設置弧長UDP自定義控制字序號"
    "必選參數", "
    - ``udpNum``: UDP自定義控制字序號，默認45
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"  

設置電弧控制UDP自定義控制字序號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldArcCtrlUdpNum(self, udpNum)``"
    "描述", "設置電弧控制UDP自定義控制字序號"
    "必選參數", "
    - ``udpNum``: UDP自定義控制字序號，默認46
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"  

設置程序槽號UDP自定義控制字序號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldSlotUdpNum(self, udpNum)``"
    "描述", "設置程序槽號UDP自定義控制字序號"
    "必選參數", "
    - ``udpNum``: UDP自定義控制字序號，默認47
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode"  

設置“禁止焊接”UDP擴展DO序號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldDisableExtDoNum(self, DONum)``"
    "描述", "設置`禁止焊接`UDP擴展DO序號"
    "必選參數", "
    - ``DONum``: UDP擴展DO序號，默認18
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

設置“協同狀態”UDP擴展DI序號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldSynStateExtDINum(self, DINum)``"
    "描述", "設置`協同狀態`UDP擴展DI序號"
    "必選參數", "
    - ``DINum``: UDP擴展DI序號，默認-1不啟用
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

獲取“協同狀態”
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetWeldSynState(self, io_type)``"
    "描述", "獲取`協同狀態`"
    "必選參數", "
    - ``io_type``: 0-IO；1-UDP；2-modbusTCP
    - ``synState``: 0-非協同；1-協同
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

設置“送絲速度”UDP自定義狀態字序號
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``SetWeldWfsFeedbackUdpNum(self, udpNum)``"
    "描述", "設置`送絲速度`UDP自定義狀態字序號"
    "必選參數", "
    - ``udpNum``: UDP自定義狀態字序號，默認47
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

獲取“送絲速度”當前值
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. csv-table:: 
    :stub-columns: 1
    :widths: 10 30

    "原型", "``GetWeldWfsFeedback(self, io_type)``"
    "描述", "獲取`送絲速度`當前值"
    "必選參數", "
    - ``io_type``: 0-IO；1-UDP；2-modbusTCP
    - ``weldWfsFdbk``: 當前送絲速度
    "
    "默認參數", "無"
    "返回值", "錯誤碼 成功-0  失敗- errcode" 

焊機設置&反饋打印代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: python
    :linenos: 

    from fairino import Robot
    import time

    from fairino.Robot import AddRobotRealtimeState, RobotState


    def test_weld_set_param(robot):
        """Weld machine set parameter test (observe PLC D242~D249, D257.2)"""
        print("\n========== Weld Set Param Test ==========")

        j1 = [-143.902, -59.161, 101.339, -130.844, -90.116, -56.026]
        j2 = [-112.507, -77.118, 129.920, -141.195, -89.783, -24.639]
        d1 = [436.675, 437.436, 148.030, 178.907, 0.265, 1.550]
        d2 = [75.368, 437.428, 148.031, 178.907, 0.265, 1.549]
        ex = [0.0, 0.0, 0.0, 0.0]
        zeroOff = [0.0, 0.0, 0.0, 0.0, 0.0, 0.0]

        # 1) Select arc welding + Miller welder; io_type=1 means UDP link
        rtn = robot.SetWeldType(0)  # 0-arc welding, 1-laser welding
        print(f"SetWeldType(arc): {rtn}")
        rtn = robot.SetWeldCompany(104)  # 104-Miller
        print(f"SetWeldCompany(Miller): {rtn}")
        rtn = robot.ExtDevLoadUDPDriver()  # Establish robot UDP peripheral communication
        print(f"ExtDevLoadUDPDriver: {rtn}")
        time.sleep(2)

        rtn = robot.MoveL(desc_pos=d1, tool=0, user=0, joint_pos=j1,
                        vel=100, acc=100, ovl=100, blendR=-1, blendMode=0,
                        exaxis_pos=ex, search=0, offset_flag=0, offset_pos=zeroOff,
                        oacc=100, config=0, velAccParamMode=0, overSpeedStrategy=0, speedPercent=10)
        print(f"moveL errcode:{rtn}")

        # 2) Default control words 44~47 -> D242~D245
        rtn = robot.SetweldWFSUdpNum(44)
        print(f"SetweldWFSUdpNum(44): {rtn}")
        rtn = robot.SetWeldArcLenUdpNum(45)
        print(f"SetWeldArcLenUdpNum(45): {rtn}")
        rtn = robot.SetWeldArcCtrlUdpNum(46)
        print(f"SetWeldArcCtrlUdpNum(46): {rtn}")
        rtn = robot.SetWeldSlotUdpNum(47)
        print(f"SetWeldSlotUdpNum(47): {rtn}")
        time.sleep(3)

        rtn = robot.SetWeldWFS(1, 300.0)  # Wire feed speed 300
        print(f"SetWeldWFS(300): {rtn}")
        rtn = robot.SetWeldArcLen(1, 0)  # Arc length 0 (500 is middle value)
        print(f"SetWeldArcLen(0): {rtn}")
        rtn = robot.SetWeldArcCtrl(1, 25)  # Arc control 25 (default)
        print(f"SetWeldArcCtrl(25): {rtn}")
        rtn = robot.SetWeldSlot(1, 1)  # Program slot 1
        print(f"SetWeldSlot(1): {rtn}")
        print(">>> Please confirm PLC D242~D245 updated to 300/0/25/1")
        time.sleep(3)

        rtn = robot.MoveL(desc_pos=d2, tool=0, user=0, joint_pos=j2,
                        vel=100, acc=100, ovl=100, blendR=-1, blendMode=0,
                        exaxis_pos=ex, search=0, offset_flag=0, offset_pos=zeroOff,
                        oacc=100, config=0, velAccParamMode=0, overSpeedStrategy=0, speedPercent=10)
        print(f"moveL errcode:{rtn}")

        # 3) Custom control words 48~51 -> D246~D249
        rtn = robot.SetweldWFSUdpNum(48)
        print(f"SetweldWFSUdpNum(48): {rtn}")
        rtn = robot.SetWeldArcLenUdpNum(49)
        print(f"SetWeldArcLenUdpNum(49): {rtn}")
        rtn = robot.SetWeldArcCtrlUdpNum(50)
        print(f"SetWeldArcCtrlUdpNum(50): {rtn}")
        rtn = robot.SetWeldSlotUdpNum(51)
        print(f"SetWeldSlotUdpNum(51): {rtn}")
        time.sleep(3)

        # 4) Write same control words (48~51) for 10 cycles, each value +1 per round
        for i in range(1, 11):
            wfs = 350.0 + i
            arcLen = 10 + i
            arcCtrl = 30 + i
            slot = 1 + (i - 1) % 8  # Slot range 1~8, wrap around

            rtn = robot.SetWeldWFS(1, wfs)
            rtn = robot.SetWeldArcLen(1, arcLen)
            rtn = robot.SetWeldArcCtrl(1, arcCtrl)
            rtn = robot.SetWeldSlot(1, slot)

            print(f">>> [{i}/10] D246~D249 should update to {wfs}/{arcLen}/{arcCtrl}/{slot}")
            time.sleep(0.5)

        rtn = robot.MoveL(desc_pos=d1, tool=0, user=0, joint_pos=j1,
                        vel=100, acc=100, ovl=100, blendR=-1, blendMode=0,
                        exaxis_pos=ex, search=0, offset_flag=0, offset_pos=zeroOff,
                        oacc=100, config=0, velAccParamMode=0, overSpeedStrategy=0, speedPercent=10)
        print(f"moveL errcode:{rtn}")

        # 5) Disable welding: extended DO default 18 -> D257.2
        rtn = robot.SetWeldDisableExtDoNum(18)
        print(f"SetWeldDisableExtDoNum(18): {rtn}")
        rtn = robot.SetWeldDisable(1, 1)
        print(f"SetWeldDisable(1): {rtn}")
        print(">>> Please confirm PLC D257.2 is set to 1, auto restore to 0 after 5 seconds")
        time.sleep(1.5)
        rtn = robot.SetWeldDisable(1, 0)
        print(f"SetWeldDisable(0): {rtn}")

        rtn = robot.MoveL(desc_pos=d2, tool=0, user=0, joint_pos=j2,
                        vel=100, acc=100, ovl=100, blendR=-1, blendMode=0,
                        exaxis_pos=ex, search=0, offset_flag=0, offset_pos=zeroOff,
                        oacc=100, config=0, velAccParamMode=0, overSpeedStrategy=0, speedPercent=10)
        print(f"moveL errcode:{rtn}")


    def test_weld_feedback(robot):
        """Weld machine feedback print test"""
        print("\n========== Weld Feedback Test ==========")

        rtn = robot.SetWeldType(0)  # 0-arc welding, 1-laser welding
        print(f"SetWeldType(arc): {rtn}")
        rtn = robot.SetWeldCompany(104)  # 104-Miller
        print(f"SetWeldCompany(Miller): {rtn}")
        rtn = robot.ExtDevLoadUDPDriver()  # Establish robot UDP peripheral communication
        print(f"ExtDevLoadUDPDriver: {rtn}")
        rtn = robot.SetWeldSynStateExtDINum(0)  # Set sync state DI
        print(f"SetWeldSynStateExtDINum: {rtn}")
        rtn = robot.SetWeldWfsFeedbackUdpNum(47)  # Set wire feed speed feedback UDP status word number
        print(f"SetWeldWfsFeedbackUdpNum(47): {rtn}")
        time.sleep(3)

        count = 1800
        for i in range(count):
            # Get robot real-time state (voltage/current)
            stateRtn, pkg = robot.GetRobotRealTimeState()

            # Get wire feed speed feedback (io_type=1 UDP)
            wfsRtn, wfs = robot.GetWeldWfsFeedback(1)

            # Get sync state (io_type=1 UDP)
            synRtn, synState = robot.GetWeldSynState(1)
            # Get robot error code
            errRtn, errorcode = robot.GetRobotErrorCode()

            print(f"[{i}] Voltage={pkg.weldVoltage:.2f}V Current={pkg.weldCurrent:.2f}A "
                f"WFS={wfs:.2f}(rtn={wfsRtn}) Sync={synState}(rtn={synRtn}) "
                f"MainErr={errorcode[0]} SubErr={errorcode[1]}(rtn={errRtn}) stateRtn={stateRtn}")
            print(f"pkg.jt_cur_pos[5]: {pkg.jt_cur_pos[5]}")
            time.sleep(0.5)


    def main():
        # Establish connection with the robot controller
        rtn = AddRobotRealtimeState([
            RobotState.WeldVoltage,
            RobotState.WeldCurrent,
        ])

        robot = Robot.RPC('192.168.58.2')
        time.sleep(0.5)  # Wait for connection and data reception

        # Run the desired test (uncomment one at a time)
        # test_weld_set_param(robot)
        test_weld_feedback(robot)
        # Close connection
        robot.CloseRPC()


    if __name__ == "__main__":
        main()