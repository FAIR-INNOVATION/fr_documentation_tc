機器人外設
============

.. toctree:: 
    :maxdepth: 5

配置夾爪
++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  配置夾爪
    * @param  [in] config .company  夾爪廠商，1-Robotiq，2-慧靈，3-天機，4-大寰，5-知行
    * @param  [in] config .device  設備號，Robotiq(0-2F-85系列)，慧靈(0-NK系列,1-Z-EFG-100)，天機(0-TEG-110)，大寰(0-PGI-140)，知行(0-CTPM2F20)
    * @param  [in] config .softvesion  軟件版本號，暫不使用，默認爲0
    * @param  [in] config .bus 設備掛在末端總線位置，暫不使用，默認爲0
    * @return  錯誤碼
    */
    int SetGripperConfig(DeviceConfig config);

獲取夾爪配置
++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  獲取夾爪配置
    * @param  [out] config .company  夾爪廠商，1-Robotiq，2-慧靈，3-天機，4-大寰，5-知行
    * @param  [out] config .device  設備號，Robotiq(0-2F-85系列)，慧靈(0-NK系列,1-Z-EFG-100)，天機(0-TEG-110)，大寰(0-PGI-140)，知行(0-CTPM2F20)
    * @param  [out] config .softvesion  軟件版本號，暫不使用，默認爲0
    * @param  [out] config .bus 設備掛在末端總線位置，暫不使用，默認爲0
    * @return  錯誤碼
    */
    int GetGripperConfig(DeviceConfig config);

激活夾爪
++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  激活夾爪
    * @param  [in] index  夾爪編號
    * @param  [in] act  0-復位，1-激活
    * @return  錯誤碼
    */
    int ActGripper(int index, int act); 

控制夾爪
++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  控制夾爪
    * @param  [in] index  夾爪編號
    * @param  [in] pos  位置百分比，範圍[0~100]
    * @param  [in] vel  速度百分比，範圍[0~100]
    * @param  [in] force  力矩百分比，範圍[0~100]
    * @param  [in] max_time  最大等待時間，範圍[0~30000]，單位ms
    * @param  [in] block  0-阻塞，1-非阻塞
    * @param  [in] type 夾爪類型，0-平行夾爪；1-旋轉夾爪
    * @param  [in] rotNum 旋轉圈數
    * @param  [in] rotVel 旋轉速度百分比[0-100]
    * @param  [in] rotTorque 旋轉力矩百分比[0-100]
    * @return 錯誤碼
    */
    int MoveGripper(int index, int pos, int vel, int force, int max_time, int block, int type, double rotNum, int rotVel, int rotTorque); 

獲取夾爪運動狀態
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  獲取夾爪運動狀態（401版本起，末端協議與已適配設備夾爪運動狀態反饋定義統一）
    * @param  [out] fault  0-無錯誤，其他-有錯誤
    * @param  [out] staus  0-運動未完成，1-運動完成未檢測到物體 2-運動完成檢測到物體 3-運動完成檢測到物體掉落
    * @return  錯誤碼
    */
    public List<Integer> GetGripperMotionDone()
    
等待夾爪運動狀態
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  等待夾爪運動狀態（401版本起，末端協議與已適配設備夾爪運動狀態反饋定義統一）
    * @param  [in]  staus  0-運動未完成，1-運動完成未檢測到物體 2-運動完成檢測到物體 3-運動完成檢測到物體掉落
    * @param  [in] timeout 超時時間（ms） -1永久等待
    * @param  [in] strategy  0-停止報錯，1-繼續運行
    * @param  [in] type  0-平行夾爪，1-旋轉夾爪
    * @return  錯誤碼
    */
    public int GripperWaitMotionDone(int staus, int timeout, int strategy, int type)

等待夾爪運動狀態程式碼範例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public void TestGetGripperMotionDone()
    {
        int rtn;
        int status = 0;
        int fault = 0;
        ROBOT_STATE_PKG pkg = new ROBOT_STATE_PKG();

        // 夾爪張開
        rtn = robot.MoveGripper(2, 50, 50, 100, 30000, 0, 0, 0, 0, 0);
        System.out.println("MoveGripper(張開) ret=" + rtn);
        robot.Sleep(2000);
        pkg = robot.GetRobotRealTimeState();
        System.out.println(" gripper_motiondone " + pkg.gripper_motiondone);
        // 夾爪閉合
        rtn = robot.MoveGripper(2, 90, 100, 100, 30000, 0, 0, 0, 0, 0);
        System.out.println("MoveGripper(閉合) ret=" + rtn);
        robot.Sleep(2000);
        pkg = robot.GetRobotRealTimeState();
        System.out.println(" gripper_motiondone " + pkg.gripper_motiondone);
        // 等待運動完成未檢測到物體，超時5s，停止報錯
        rtn = robot.GripperWaitMotionDone(2, 5000, 0, 0);
        System.out.println("GripperWaitMotionDone(等待完成未檢測到物體) ret=" + rtn);

        while (true)
        {
            List<Integer> result = robot.GetGripperMotionDone();
            fault = result.get(1);
            status = result.get(2);
            System.out.println("motion status:" + fault + "," + status);
            pkg = robot.GetRobotRealTimeState();
            System.out.println(" error code " + pkg.main_code + "," + pkg.sub_code);
            robot.Sleep(500);
        }
    }
    
獲取夾爪激活狀態
++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  獲取夾爪激活狀態
    * @return  List[0]:錯誤碼; List[1] : fault  0-無錯誤，1-有錯誤; List[2]: status  bit0~bit15對應夾爪編號0~15，bit=0爲未激活，bit=1爲激活
    */
    List<Number> GetGripperActivateStatus()

獲取夾爪位置
++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  獲取夾爪位置
    * @return  List[0]:錯誤碼; List[1] : fault  0-無錯誤，1-有錯誤; List[2]: position  位置百分比，範圍0~100%
    */
    List<Number> GetGripperCurPosition()

獲取夾爪速度
++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  獲取夾爪速度
    * @return  List[0]:錯誤碼; List[1] : fault  0-無錯誤，1-有錯誤; List[2]: speed  速度百分比，範圍0~100%
    */
    List<Number> GetGripperCurSpeed()

獲取夾爪電流
++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  獲取夾爪電流
    * @return  List[0]:錯誤碼; List[1] : fault  0-無錯誤，1-有錯誤; List[2]: current  電流百分比，範圍0~100%
    */
    List<Number> GetGripperCurCurrent()

獲取夾爪電壓
++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  獲取夾爪電壓
    * @return List[0]:錯誤碼; List[1] : fault  0-無錯誤，1-有錯誤; List[2]:voltage  電壓,單位0.1V
    */
    List<Number> GetGripperVoltage()

獲取夾爪溫度
++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  獲取夾爪溫度
    * @return List[0]:錯誤碼; List[1] : fault  0-無錯誤，1-有錯誤; List[2]:temp  溫度，單位℃
    */
    List<Number> GetGripperTemp()

計算預抓取點-視覺
++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 計算預抓取點-視覺 
    * @param [in] desc_pos  抓取點笛卡爾位姿
    * @param [in] zlength   z軸偏移量
    * @param [in] zangle    繞z軸旋轉偏移量
    * @param [out] pre_pos  獲取點
    * @return 錯誤碼 
    */ 
    int ComputePrePick(DescPose desc_pos, double zlength, double zangle, DescPose pre_pos);

計算撤退點-視覺
++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 計算撤退點-視覺 
    * @param [in] desc_pos  抓取點笛卡爾位姿
    * @param [in] zlength   z軸偏移量 
    * @param [in] zangle    繞z軸旋轉偏移量
    * @param [out] post_poss 撤退點
    * @return 錯誤碼 
    */ 
    int ComputePostPick(DescPose desc_pos, double zlength, double zangle, DescPose post_pos);

機器人夾爪操作代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestGripper(Robot robot)
    {
        int company = 4;
        int device = 0;
        int softversion = 0;
        int bus = 2;
        int index = 2;
        int act = 0;
        int max_time = 30000;
        int block = 0;

        int current_pos = 0;
        int current = 0;
        int voltage = 0;
        int temp = 0;
        int speed = 0;

        DeviceConfig cnn=new DeviceConfig(company,device,softversion,bus);
        robot.SetGripperConfig(cnn);
        robot.GetGripperConfig(cnn);

        robot.ActGripper(index, act);
        robot.Sleep(1000);
        act = 1;
        robot.ActGripper(index, act);
        robot.Sleep(1000);

        robot.MoveGripper(index, 100, 50, 50, max_time, block, 0, 0, 0, 0);
        robot.Sleep(1000);
        robot.MoveGripper(index, 0, 50, 0, max_time, block, 0, 0, 0, 0);

        List<Integer> stat=new ArrayList<>();
        stat=robot.GetGripperMotionDone();

        List<Number> list=new ArrayList<>();
        list=robot.GetGripperActivateStatus();

        list=robot.GetGripperCurPosition();

        list=robot.GetGripperCurCurrent();

        list=robot.GetGripperVoltage();

        list=robot.GetGripperTemp();

        list=robot.GetGripperCurSpeed();

        int retval = 0;
        DescPose prepick_pose = new DescPose(){};
        DescPose postpick_pose = new DescPose(){};

        DescPose p1Desc=new DescPose(-419.524, -13.000, 351.569, -178.118, 0.314, 3.833);
        DescPose p2Desc=new DescPose(-321.222, 185.189, 335.520, -179.030, -1.284, -29.869);

        retval = robot.ComputePrePick(p1Desc, 10, 0, prepick_pose);

        retval = robot.ComputePostPick(p2Desc, -10, 0, postpick_pose);
        return 0;
    }

獲取旋轉夾爪的旋轉圈數
++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  獲取旋轉夾爪的旋轉圈數
    * @return List[0]:錯誤碼 List[1]: 0-無錯誤，1-有錯誤 List[2]:旋轉圈數
    */
    List<Number> GetGripperRotNum(); 

獲取旋轉夾爪的旋轉速度百分比
++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  獲取旋轉夾爪的旋轉速度百分比
    * @return List[0]:錯誤碼 List[1]: 0-無錯誤，1-有錯誤 List[2]:旋轉速度百分比
    */
    List<Number> GetGripperRotSpeed(); 

獲取旋轉夾爪的旋轉力矩百分比
++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  獲取旋轉夾爪的旋轉力矩百分比
    * @return List[0]:錯誤碼 List[1]: 0-無錯誤，1-有錯誤 List[2]:旋轉力矩百分比
    */
    List<Number> GetGripperRotTorque(); 

代碼示獲取旋轉夾爪狀態代碼示例
++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestRotGripperState(Robot robot)
    {
        int fault = 0;
        List<Number> rotNum=new ArrayList<>();
        List<Number> rotSpeed=new ArrayList<>();
        List<Number> rotTorque=new ArrayList<>();

        rotNum=robot.GetGripperRotNum();
        rotSpeed=robot.GetGripperRotSpeed();
        rotTorque=robot.GetGripperRotTorque();
        System.out.println("gripper rot num :"+rotNum.get(2)+ ", gripper rotSpeed :"+rotSpeed.get(2)+",gripper rotTorque : "+rotTorque.get(2));

        return 0;
    }

傳動帶啓動、停止
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  傳動帶啓動、停止
    * @param  [in] status 狀態，1-啓動，0-停止
    * @return  錯誤碼
    */
    int ConveyorStartEnd(int status);

記錄IO檢測點
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  記錄IO檢測點
    * @return  錯誤碼
    */
    int ConveyorPointIORecord();

記錄A點
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  記錄A點
    * @return  錯誤碼
    */
    int ConveyorPointARecord(); 

記錄參考點
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  記錄參考點
    * @return  錯誤碼
    */
    int ConveyorRefPointRecord();

記錄B點
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  記錄B點
    * @return 錯誤碼
    */
    int ConveyorPointBRecord(); 

傳送帶工件IO檢測
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 傳送帶工件IO檢測
    * @param [in] max_t 最大檢測時間，單位ms
    * @return 錯誤碼 
    */ 
    int ConveyorIODetect(int max_t);

獲取物體當前位置
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 獲取物體當前位置
    * @param [in] mode 1-跟蹤抓取，2-跟蹤運動，3-TPD跟蹤
    * @return 錯誤碼 
    */ 
    int ConveyorGetTrackData(int mode);

傳動帶跟蹤開始
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 傳動帶跟蹤開始
    * @param [in] status 狀態，1-啓動，0-停止
    * @return 錯誤碼 
    */ 
    int ConveyorTrackStart(int status);

傳動帶跟蹤停止
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 傳動帶跟蹤停止
    * @return 錯誤碼 
    */ 
    int ConveyorTrackEnd();

傳動帶參數配置
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionchanged:: Java SDK-v1.0.4-3.8.1

.. code-block:: Java
    :linenos:

    /**
    * @brief  傳動帶參數配置
    * @param [in] encChannel 編碼器通道 1~2
    * @param [in] resolution 編碼器轉一圈的脈衝數
    * @param [in] lead 編碼器轉一圈傳送帶行走距離
    * @param [in] wpAxis 工件座標系編號 針對跟蹤運動功能選擇工件座標系編號，跟蹤抓取、TPD跟蹤設爲0
    * @param [in] vision 是否配視覺  0 不配  1 配
    * @param [in] speedRadio 速度比  針對傳送帶跟蹤抓取選項（1-100）  其他選項默認爲1
    * @return 錯誤碼
    */
    int ConveyorSetParam(int encChannel, int resolution, double lead, int wpAxis, int vision, double speedRadio, int followType, int startDis, int endDis); 

設置傳動帶抓取點補償
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 設置傳動帶抓取點補償
    * @param [in] cmp 補償位置 double[3]{x, y, z}
    * @return 錯誤碼 
    */ 
    int ConveyorCatchPointComp(Object[] cmp);

傳動帶直線運動
+++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 直線運動
    * @param [in] name 運動點描述
    * @param [in] tool 工具座標號，範圍[0~14]
    * @param [in] wobj 工件座標號，範圍[0~14]
    * @param [in] vel 速度百分比，範圍[0~100]
    * @param [in] acc 加速度百分比，範圍[0~100],暫不開放
    * @param [in] ovl 速度縮放因子，範圍[0~100]
    * @param [in] blendR [-1.0]-運動到位(阻塞)，[0~1000.0]-平滑半徑(非阻塞)，單位mm
    * @return 錯誤碼 
    */ 
    int ConveyorTrackMoveL(String name, int tool, int wobj, double vel, double acc, double ovl, double blendR);   

傳送帶通訊輸入檢測
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.4-3.8.1

.. code-block:: Java
    :linenos:

    /** 
    * @brief 傳送帶通訊輸入檢測
    * @param [in] timeout 等待超時時間ms
    * @return 錯誤碼
    */
    int ConveyorComDetect(int timeout);

傳送帶通訊輸入檢測觸發
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.4-3.8.1

.. code-block:: Java
    :linenos:

    /** 
    * @brief 傳送帶通訊輸入檢測觸發
    * @param [in] timeout 等待超時時間ms
    * @return 錯誤碼
    */
    int ConveyorComDetectTrigger();

機器人傳送帶操作示例程序
++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestConveyor(Robot robot)
    {
        int retval = 0;

        retval = robot.ConveyorStartEnd(1);

        retval = robot.ConveyorPointIORecord();

        retval = robot.ConveyorPointARecord();

        retval = robot.ConveyorRefPointRecord();

        retval = robot.ConveyorPointBRecord();

        retval = robot.ConveyorStartEnd(0);

        retval = 0;

        retval = robot.ConveyorSetParam(1,10000,200,0,0,20,0,0,100);

        Object[] cmp = new Object[]{ 0.0, 0.0, 0.0 };
        retval = robot.ConveyorCatchPointComp(cmp);

        int index = 1;
        int max_time = 30000;
        int block = 0;
        retval = 0;

        DescPose p1Desc=new DescPose(-419.524, -13.000, 351.569, -178.118, 0.314, 3.833);
        DescPose p2Desc=new DescPose(-321.222, 185.189, 335.520, -179.030, -1.284, -29.869);


        retval = robot.MoveCart(p1Desc, 1, 0, 100.0, 100.0, 100.0, -1.0, -1);

        retval = robot.WaitMs(1);

        retval = robot.ConveyorTrackStart(1);

        retval = robot.ConveyorTrackMoveL("cvrCatchPoint", 1, 0, 100, 100, 100, -1.0);

        retval = robot.MoveGripper(index, 51, 40, 30, max_time, block, 0, 0, 0, 0);

        retval = robot.ConveyorTrackMoveL("cvrRaisePoint", 1, 0, 100, 100, 100, -1.0);

        retval = robot.ConveyorTrackEnd();

        robot.MoveCart(p2Desc, 1, 0, 100.0, 100.0, 100.0, -1.0, -1);

        retval = robot.MoveGripper(index, 100, 40, 10, max_time, block, 0, 0, 0, 0);

        return 0;
    }

傳送帶原地跟蹤參數配置
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  傳送帶原地跟蹤參數配置
    * @param  [in] trackMode 0-時間；1-距離；2-時間和距離任意滿足一個
    * @param  [in] trackTime 跟蹤時間，單位s
    * @param  [in] trackDis 跟蹤距離
    * @return  錯誤碼
    */
    public int SetStationaryTrackPara(int trackMode, double trackTime, int trackDis)

傳送帶原地跟蹤代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestStationaryTrack(Robot robot)
    {
        System.out.println("\n========== 傳送帶靜止跟蹤測試 ==========");

        int rtn;

        JointPos j1 = new JointPos(-35.146, -102.684, 120.805, -100.401, -90.295, 150.105);
        DescPose d1 = new DescPose(-121.814, -348.341, 209.978, -173.152, -3.585, -5.446);

        ExaxisPos ex = new ExaxisPos(0, 0, 0, 0);
        DescPose zeroOff = new DescPose(0, 0, 0, 0, 0, 0);

        int tool = 1;
        int workpiece = 1;

        rtn = robot.ConveyorSetParam(0, 10000, 200, 0, 0, 10,0,0,0);


        robot.MoveJ(j1, d1, tool, workpiece, 100, 100, 100, ex, -1, 0, zeroOff);

        // Step 1: SetDO 控制訊號
        System.out.println("--- Step 1: SetDO(6,1) ---");
        rtn = robot.SetDO(6, 1, 0, 0);
        System.out.println("  SetDO(6,1) rtn=" + rtn);

        // Step 2: 傳送帶跟蹤開始
        System.out.println("--- Step 2: ConveyorTrackStart(2) ---");
        rtn = robot.ConveyorTrackStart(2);
        System.out.println("  ConveyorTrackStart(2) rtn=" + rtn);

        // Step 3: 工件IO檢測
        System.out.println("--- Step 3: ConveyorIODetect(10000) ---");
        rtn = robot.ConveyorIODetect(10000);
        System.out.println("  ConveyorIODetect(10000) rtn=" + rtn);

        // Step 4: 獲取跟蹤數據
        System.out.println("--- Step 4: ConveyorGetTrackData(2) ---");
        rtn = robot.ConveyorGetTrackData(2);
        System.out.println("  ConveyorGetTrackData(2) rtn=" + rtn);

        // Step 5: 靜止跟蹤參數配置 (時間模式, 200s, 距離5)
        System.out.println("--- Step 5: SetStationaryTrackPara(0,200,5) ---");
        rtn = robot.SetStationaryTrackPara(0, 5, 5);
        System.out.println("  SetStationaryTrackPara(0,200,5) rtn=" + rtn);

        // Step 6: 執行靜止跟蹤運動
        System.out.println("--- Step 6: MoveStationary() ---");
        rtn = robot.MoveStationary();
        robot.WaitStationaryMotionDone();
        System.out.println("  MoveStationary() rtn=" + rtn);

        // Step 7: 傳送帶跟蹤結束
        System.out.println("--- Step 7: ConveyorTrackEnd() ---");
        rtn = robot.ConveyorTrackEnd();
        System.out.println("  ConveyorTrackEnd() rtn=" + rtn);

        // Step 8: SetDO 關閉訊號
        System.out.println("--- Step 8: SetDO(6,0) ---");
        rtn = robot.SetDO(6, 0, 0, 0);
        System.out.println("  SetDO(6,0) rtn=" + rtn);

        System.out.println("\n========== 靜止跟蹤測試完成 ==========");
        return 0;
    }

末端傳感器配置
+++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 末端傳感器配置
    * @param [in] config idCompany 廠商，18-JUNKONG；25-HUIDE
    * @param [in] config idDevice 類型，0-JUNKONG/RYR6T.V1.0
    * @param [in] config idSoftware 軟件版本，0-J1.0/HuiDe1.0(暫未開放)
    * @param [in] config idBus 掛載位置，1-末端1號口；2-末端2號口...8-末端8號口(暫未開放)
    * @return 錯誤碼
    */
    int AxleSensorConfig(DeviceConfig config);

獲取末端傳感器配置
+++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 獲取末端傳感器配置
    * @param [out] config idCompany 廠商，18-JUNKONG；25-HUIDE
    * @param [out] config idDevice 類型，0-JUNKONG/RYR6T.V1.0
    * @return 錯誤碼
    */
    int AxleSensorConfigGet(DeviceConfig config);

末端傳感器激活
+++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 末端傳感器激活
    * @param [in] actFlag 0-復位；1-激活
    * @return 錯誤碼
    */
    int AxleSensorActivate(int actFlag);

末端傳感器寄存器寫入
+++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 末端傳感器寄存器寫入
    * @param [in] devAddr  設備地址編號 0-255
    * @param [in] regHAddr 寄存器地址高8位
    * @param [in] regLAddr 寄存器地址低8位
    * @param [in] regNum  寄存器個數 0-255
    * @param [in] data1 寫入寄存器數值1
    * @param [in] data2 寫入寄存器數值2
    * @param [in] isNoBlock 0-阻塞；1-非阻塞
    * @return 錯誤碼
    */
    int AxleSensorRegWrite(int devAddr, int regHAddr, int regLAddr, int regNum, int data1, int data2, int isNoBlock);

末端傳感器代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestAxleSensor(Robot robot)
    {
        DeviceConfig con=new DeviceConfig(18,0,0,1);
        robot.AxleSensorConfig(con);
        int company = -1;
        int type = -1;
        robot.AxleSensorConfigGet(con);

        int rtn = robot.AxleSensorActivate(1);

        robot.Sleep(1000);

        rtn = robot.AxleSensorRegWrite(1, 4, 6, 1, 0, 0, 0);
        return 0;
    }

獲取機器人外設協議
+++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 獲取機器人外設協議
    * @return List[0]:錯誤碼; List[1] : int protocol 機器人外設協議號 4096-擴展軸控制卡；4097-ModbusSlave；4098-ModbusMaster 
    */
    List<Integer> GetExDevProtocol();

設置機器人外設協議
+++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 設置機器人外設協議
    * @param [in] protocol 機器人外設協議號 4096-擴展軸控制卡；4097-ModbusSlave；4098-ModbusMaster
    * @return 錯誤碼 
    */
    int SetExDevProtocol(int protocol);

設置機器人外設協議示例程序
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestExDevProtocol(Robot robot)
    {
        int protocol = 4096;
        int rtn = robot.SetExDevProtocol(protocol);
        List<Integer> integer=new ArrayList<>();
        integer = robot.GetExDevProtocol();

        return 0;
    }

獲取末端通訊參數
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 獲取末端通訊參數
    * @param [out] param 末端通訊參數
    * @return 錯誤碼 
    */
    int GetAxleCommunicationParam(AxleComParam param)

設置末端通訊參數
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 設置末端通訊參數
    * @param [in] param 末端通訊參數
    * @return 錯誤碼 
    */
    int SetAxleCommunicationParam(AxleComParam param)

設置末端文件傳輸類型
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 設置末端文件傳輸類型
    * @param [in] type 1-MCU升級文件；2-LUA文件
    * @return  錯誤碼
    */
    public int SetAxleFileType(int type)

設置啓用末端LUA執行
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 設置啓用末端LUA執行
    * @param [in] enable 0-不啓用；1-啓用
    * @return  錯誤碼
    */
    public int SetAxleLuaEnable(int enable)

末端LUA文件異常錯誤恢復
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 末端LUA文件異常錯誤恢復
    * @param [in] status 0-不恢復；1-恢復
    * @return  錯誤碼
    */
    public int SetRecoverAxleLuaErr(int status)

獲取末端LUA執行使能狀態
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 獲取末端LUA執行使能狀態
    * @param [out] status[0]: 0-未使能；1-已使能
    * @return  錯誤碼
    */
    int GetAxleLuaEnableStatus(int[] status)

設置末端LUA末端設備啟用類型
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 設置末端LUA末端設備啟用類型
    * @param forceSensorEnable 力傳感器啟用狀態，0-不啟用；1-啟用
    * @param gripperEnable 夾爪啟用狀態，0-不啟用；1-啟用
    * @param IOEnable IO設備啟用狀態，0-不啟用；1-啟用
    * @param dexhandEnable 靈巧手啟用狀態，0-不啟用；1-啟用
    * @param suckerEnable 末端吸盤設備啟用狀態，0-不啟用；1-啟用；
    * 默認-1：不傳或傳-1時按原四參數下發，兼容未升級控制器
    * @return  錯誤碼
    */
    public int SetAxleLuaEnableDeviceType(int forceSensorEnable, int gripperEnable, int IOEnable, int dexhandEnable, int suckerEnable)

獲取末端LUA末端設備啟用類型
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 獲取末端LUA末端設備啟用類型
    * @param enable enable[0]:forceSensorEnable 力傳感器啟用狀態，0-不啟用；1-啟用
    * @param enable enable[1]:gripperEnable 夾爪啟用狀態，0-不啟用；1-啟用
    * @param enable enable[2]:IOEnable IO設備啟用狀態，0-不啟用；1-啟用
    * @param enable enable[3]:dexhandEnable 靈巧手啟用狀態，0-不啟用；1-啟用
    * @param enable enable[4]:suckerEnable 末端吸盤設備啟用狀態，0-不啟用；1-啟用
    * @return  錯誤碼
    */
    public int GetAxleLuaEnableDeviceType(int[] enable)

獲取當前配置的末端設備
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 獲取當前配置的末端設備
    * @param forceSensorEnable 力傳感器啟用設備編號 0-未啟用；1-啟用
    * @param gripperEnable 夾爪啟用設備編號，0-不啟用；1-啟用
    * @param IODeviceEnable IO設備啟用設備編號，0-不啟用；1-啟用
    * @param dexhandEnable 靈巧手啟用狀態，0-不啟用；1-啟用
    * @param suckerEnable 末端吸盤啟用設備編號，0-不啟用；1-啟用（逗號串第40~47項）
    * @return  錯誤碼
    */
    public int GetAxleLuaEnableDevice(int[] forceSensorEnable, int[] gripperEnable, int[] IODeviceEnable, int[] dexhandEnable, int[] suckerEnable)

設置啟用夾爪動作控制功能
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
     * @brief 設置啟用夾爪動作控制功能
     * @param id 夾爪設備編號
     * @param func func[0]-夾爪使能；func[1]-夾爪初始化；func[2]-位置設置；func[3]-速度設置；func[4]-力矩設置；func[6]-讀夾爪狀態；
        func[7]-讀初始化狀態；func[8]-讀故障碼；func[9]-讀位置；func[10]-讀速度；func[11]-讀力矩; func[12]-旋轉夾爪旋轉圈數設置； 
        func[13]-旋轉夾爪旋轉速度設置； func[14]-旋轉夾爪旋轉力矩設置； func[15]-讀旋轉夾爪狀態；func[16]-讀旋轉夾爪初始化狀態；
        func[17]-讀旋轉夾爪圈數；func[18]-讀旋轉夾爪速度；func[19]-讀旋轉夾爪力矩；func[20]-多軸同步運動設置；func[21]-故障清除指令；
        func[22]-單軸運行狀態；func[23]-所有軸運行狀態；
     * @return  錯誤碼
     */
    public int SetAxleLuaGripperFunc(int id, int[] func)

獲取啟用夾爪動作控制功能
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
     * @brief 獲取啟用夾爪動作控制功能
     * @param id 夾爪設備編號
     * @param func func[0]-夾爪使能；func[1]-夾爪初始化；func[2]-位置設置；func[3]-速度設置；func[4]-力矩設置；func[6]-讀夾爪狀態；
        func[7]-讀初始化狀態；func[8]-讀故障碼；func[9]-讀位置；func[10]-讀速度；func[11]-讀力矩; func[12]-旋轉夾爪旋轉圈數設置； 
        func[13]-旋轉夾爪旋轉速度設置； func[14]-旋轉夾爪旋轉力矩設置； func[15]-讀旋轉夾爪狀態；func[16]-讀旋轉夾爪初始化狀態；
        func[17]-讀旋轉夾爪圈數；func[18]-讀旋轉夾爪速度；func[19]-讀旋轉夾爪力矩；func[20]-多軸同步運動設置；func[21]-故障清除指令；
        func[22]-單軸運行狀態；func[23]-所有軸運行狀態；
     * @return  錯誤碼
     */
    public int GetAxleLuaGripperFunc(int id, int[] func)

機器人Ethercat從站文件寫入
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
     * @brief 機器人Ethercat從站文件寫入
     * @param type 從站文件類型，1-升級從站文件；2-升級從站配置文件
     * @param slaveID 從站號
     * @param fileName 上傳文件名
     * @return  錯誤碼
     */
    public int SlaveFileWrite(int type, int slaveID, String fileName)

上傳末端Lua開放協議文件
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
     * @brief 上傳末端Lua開放協議文件
     * @param filePath 本地lua文件路徑名 ".../AXLE_LUA_End_DaHuan.lua"
     * @return 錯誤碼
     */
    public int AxleLuaUpload(String filePath)

機器人Ethercat從站進入boot模式
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
     * @brief 機器人Ethercat從站進入boot模式
     * @return  錯誤碼
     */
    public int SetSysServoBootMode()

機器人末端LUA文件操作代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestAxleLua(Robot robot)
    {
        robot.AxleLuaUpload("D://zUP/AXLE_LUA_End_DaHuan.lua");

        AxleComParam param=new AxleComParam(7, 8, 1, 0, 5, 3, 1);
        robot.SetAxleCommunicationParam(param);

        robot.GetAxleCommunicationParam(param);

        robot.SetAxleLuaEnable(1);
        int[] luaEnableStatus = new int[]{0};
        robot.GetAxleLuaEnableStatus(luaEnableStatus);
        robot.SetAxleLuaEnableDeviceType(0, 1, 0);

        int forceEnable = 0;
        int gripperEnable = 0;
        int ioEnable = 0;
        int [] enable=new int[]{0,0,0};
        robot.GetAxleLuaEnableDeviceType(enable);

        int[] func = { 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1 };
        robot.SetAxleLuaGripperFunc(1, func);
        int[] getFunc = { 0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0};
        robot.GetAxleLuaGripperFunc(1, getFunc);
        int[] getforceEnable = { 0,0,0,0,0,0,0,0};
        int[] getgripperEnable = { 0,0,0,0,0,0,0,0};
        int[] getioEnable = { 0,0,0,0,0,0,0,0};
        robot.GetAxleLuaEnableDevice(getforceEnable, getgripperEnable, getioEnable);
        for (int i = 0; i < 8; i++)
        {
            System.out.println(getforceEnable[i]);
        }
        System.out.println("getgripperEnable status : ");
        for (int i = 0; i < 8; i++)
        {
            System.out.println(getgripperEnable[i]);
        }
        System.out.println("getioEnable status : ");
        for (int i = 0; i < 8; i++)
        {
            System.out.println(getioEnable[i]);
        }
        robot.ActGripper(1, 0);
        robot.Sleep(2000);
        robot.ActGripper(1, 1);
        robot.Sleep(2000);
        robot.MoveGripper(1, 90, 10, 100, 50000, 0, 0, 0, 0, 0);
        int pos = 0;
        while (true)
        {
            ROBOT_STATE_PKG pkg=new ROBOT_STATE_PKG();
            pkg=robot.GetRobotRealTimeState();
            System.out.println("gripper pos is:"+pkg.gripper_position);
            robot.Sleep(100);
        }

    }

獲取SmartTool按鈕狀態
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.4-3.8.1

.. code-block:: Java
    :linenos:

    /**
    * @brief 獲取SmartTool按鈕狀態
    * @param [out] state SmartTool手柄按鈕狀態;(bit0:0-通信正常；1-通信掉線；bit1-撤銷操作；bit2-清空程序；bit3-A鍵；bit4-B鍵；bit5-C鍵；bit6-D鍵；bit7-E鍵；bit8-IO鍵；bit9-手自動；bit10開始)
    * @return 錯誤碼
    */
    int GetSmarttoolBtnState(int[] state)

SmartTool按鈕代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void main(String[] args) 
    {
        Robot robot = new Robot();
        robot.SetReconnectParam(true, 100, 500);//設置重連次數、間隔
        robot.LoggerInit(FrLogType.DIRECT, FrLogLevel.INFO, "D://log", 10, 10);
        int rtn = robot.RPC("192.168.58.2");
        if (rtn == 0) {
            System.out.println("rpc連接 success");
        } else {
            System.out.println("rpc連接 fail");
            return;
        }

        int[] state = {0};
        while (true)
        {
            robot.GetSmarttoolBtnState(state);

            String binaryString = String.format("%32s", Integer.toBinaryString(state[0])).replace(' ', '0');
            System.out.println("GetSmarttoolBtnState:"+binaryString);
            robot.Sleep(100);
        }
    }


上傳開放協議的Lua文件
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.8-3.8.5

.. code-block:: Java
    :linenos:

    /**
    * @brief 上傳開放協議的Lua文件
    * @param  filePath 本地開放協議lua文件路徑名
    * @return 錯誤碼
    */
    public int OpenLuaUpload(String filePath)


獲取從站板卡參數
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.8-3.8.5

.. code-block:: Java
    :linenos:

    /**
    * @brief  獲取從站板卡參數
    * @param  type  0-Ethercat，1-CClink, 3-Ethercat, 4-EIP
    * @param  version  協議版本
    * @param  connState  0-未連接 1-已連接
    * @return  錯誤碼
    */
    public int GetFieldBusConfig(int[] type, int[] version, int[] connState)

寫入從站DO
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.8-3.8.5

.. code-block:: Java
    :linenos:

    /**
    * @brief  寫入從站DO
    * @param   DOIndex  DO編號
    * @param   wirteNum  寫入的數量
    * @param   status 寫入的數值，最多寫8個
    * @return  錯誤碼
    */
    public int FieldBusSlaveWriteDO(int DOIndex, int wirteNum, int[] status)

寫入從站AO
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.8-3.8.5

.. code-block:: Java
    :linenos:

    /*
    * @brief  寫入從站AO
    * @param  AOIndex AO編號
    * @param  writeNum 寫入數量
    * @param  status 寫入數值的陣列（最多8個）,AO0~AO15為整數型,AO16~AO31為浮點型
    * @return  錯誤碼
    */
    public int FieldBusSlaveWriteAO(int AOIndex, int writeNum, double[] status)

讀取從站DI
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.8-3.8.5

.. code-block:: Java
    :linenos:

    /**
    * @brief  讀取從站DI
    * @param  DOIndex  DI編號
    * @param  readNum  讀取的數量
    * @param  status 讀取到的數值，最多讀8個
    * @return  錯誤碼
    */
    public int FieldBusSlaveReadDI(int DOIndex, int readNum, int[] status)

讀取從站AI
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.8-3.8.5

.. code-block:: Java
    :linenos:

    /**
    * @brief  讀取從站AI
    * @param  AIIndex  AI編號
    * @param  readNum  讀取的數量
    * @param  status 讀取到的數值，最多讀8個
    * @return  錯誤碼
    */
    public int FieldBusSlaveReadAI(int AIIndex, int readNum, double[] status)

等待擴展DI輸入
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.8-3.8.5

.. code-block:: Java
    :linenos:

    /**
    * @brief 等待擴展DI輸入
    * @param  DIIndex DI編號
    * @param  status 0-低電平；1-高電平
    * @param  waitMs 最大等待時間(ms)
    * @return 錯誤碼
    */
    public int FieldBusSlaveWaitDI(int DIIndex, int status, int waitMs)

等待擴展AI輸入
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.8-3.8.5

.. code-block:: Java
    :linenos:

    /**
    * @brief 等待擴展AI輸入
    * @param  AIIndex AI編號
    * @param  waitType 0-大於；1-小於
    * @param  value AI值
    * @param  waitMs 最大等待時間(ms)
    * @return 錯誤碼
    */
    public int FieldBusSlaveWaitAI(int AIIndex, int waitType, double value, int waitMs)

從站模式相關接口指令代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void testFieldBusBoard(Robot robot)
    {
        //上傳並加載開放協議文件
        robot.OpenLuaUpload("D://zUP/1111/CtrlDev_field.lua");
        robot.Sleep(2000);
        robot.SetCtrlOpenLUAName(3, "CtrlDev_field.lua");
        robot.UnloadCtrlOpenLUA(3);
        robot.LoadCtrlOpenLUA(3);
        robot.Sleep(8000);
        int[] type=new int[1];
        int[] version=new int[1];
        int[] connState=new int[1];
        //獲取從站板卡的協議類型、軟件版本、與PLC的連接狀態
        robot.GetFieldBusConfig(type, version, connState);
        System.out.println("type is: "+type[0]+", version is : "+version[0]+", connState is : "+connState[0]);
        //寫入DO0 = 1、DO1 = 0、DO2 = 1
        int[] ctrl =new int[8];
        ctrl[0] = 1;
        ctrl[1] = 0;
        ctrl[2] = 1;
        robot.FieldBusSlaveWriteDO(0, 3, ctrl);
        //寫入AO2 = 0x1000
        int[] ctrlAO =new int[8];
        ctrlAO[0] = 0x1000;
        robot.FieldBusSlaveWriteAO(2, 1, ctrlAO);
        int[] DI=new int[4];
        double[] AI=new double[3];
        //循環監控DI0~DI3 AI0~AI2
        for (int i = 0; i < 100; i++)
        {
            robot.FieldBusSlaveReadDI(0, 4, DI);
            System.out.println("DI0 is: "+DI[0]+", DI1 is: "+DI[1]+",DI2 is: "+DI[2]+",DI3 is: "+DI[3]);
            robot.FieldBusSlaveReadAI(0, 3, AI);
            System.out.println("AI0 is: "+AI[0]+ ",AI1 is: "+AI[1]+",AI2 is: "+AI[2]);
            robot.Sleep(10);
        }
        //等待DI0是否爲1，等待時間100ms，並打印結果
        int ret = robot.FieldBusSlaveWaitDI(0, 1, 100);
        System.out.println("FieldBusSlaveWaitDI result is: "+ ret);
        //等待AI0是否大於400，等待時間100ms，並打印結果
        ret = robot.FieldBusSlaveWaitAI(0,0,400.00,100);
        System.out.println("FieldBusSlaveWaitAI result is: "+ ret);
        robot.CloseRPC();
    }

控制陣列式吸盤
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.8-3.8.5

.. code-block:: Java
    :linenos:

    /**
    * @brief 控制陣列式吸盤
    * @param  slaveID 從站號
    * @param  len 長度
    * @param  ctrlValue 控制值 1-按最大真空度吸取 2-按設定真空度吸取 3-停止吸取
    * @return 錯誤碼
    */
    public int SetSuckerCtrl(int slaveID, int len, int[] ctrlValue)

獲取陣列式吸盤狀態
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.8-3.8.5

.. code-block:: Java
    :linenos:

    /**
    * @brief 獲取陣列式吸盤狀態
    * @param  slaveID 從站號
    * @param  state 吸附狀態 0-釋放物體 1-檢測到工件吸附成功 2-沒有吸附到物體 3-物體脫離
    * @param  pressValue 當前真空度 單位kpa
    * @param  error 吸盤當前的錯誤碼
    * @return 錯誤碼
    */
    public int GetSuckerState(int slaveID, int[] state, int[] pressValue, int[] error)

等待吸盤狀態
++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.8-3.8.5

.. code-block:: Java
    :linenos:

    /**
    * @brief 等待吸盤狀態
    * @param  slaveID 從站號
    * @param  state 吸附狀態 0-釋放物體 1-檢測到工件吸附成功 2-沒有吸附到物體 3-物體脫離
    * @param  ms 等待最大時間
    * @return 錯誤碼
    */
    public int WaitSuckerState(int slaveID, int state, int ms)

陣列式吸盤控制指令代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void testSucker(Robot robot)
    {
        //上傳並加載開放協議文件
        robot.OpenLuaUpload("C：//項目/外設SDK/CtrlDev_sucker.lua");
        robot.Sleep(2000);
        robot.UnloadCtrlOpenLUA(1);
        robot.LoadCtrlOpenLUA(1);
        robot.Sleep(1000);
        //控制吸盤廣播模式下，按照最大能力吸附
        int[] ctrl = {1};
        robot.SetSuckerCtrl(0, 1, ctrl);
        int[] state=new int[1];
        int[] pressVlaue=new int[1];
        int[] error=new int[1];
        //循環監控1號吸盤和12號吸盤的狀態
        for (int i = 0; i < 100; i++)
        {
            robot.GetSuckerState(1, state,pressVlaue, error);
            System.out.println("sucker1 state is:"+state[0]+",pressVlaue is:"+pressVlaue[0]+",error num is"+error[0]);
            robot.GetSuckerState(12, state, pressVlaue, error);
            System.out.println("sucker12 state is :"+state[0]+", pressVlaue is:"+pressVlaue[0]+",error num is:"+error[0]);
            robot.Sleep(100);
        }
        //等待1號吸盤是否爲吸附到物體的狀態，等待時間100ms
        int ret = robot.WaitSuckerState(1, 1, 100);
        System.out.println("WaitSuckerState result is:"+ ret);
        //單播模式關閉1號和12號吸盤
        ctrl[0] = 3;
        robot.SetSuckerCtrl(1, 1, ctrl);
        robot.SetSuckerCtrl(12, 1, ctrl);
        robot.CloseRPC();
    }

激光外設打開關閉函數
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 激光外設打開關閉函數
     * @param [in] OnOff 0-關閉 1-打開
     * @param [in] weldId 焊縫ID 默認爲0
     * @return 錯誤碼
     */
    public int LaserTrackingLaserOnOff(int OnOff, int weldId)
    
激光跟蹤開始結束函數
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:
    
    /**
     * @brief 激光跟蹤開始結束函數
     * @param [in] OnOff 0-結束 1-開始
     * @param [in] coordId 激光外設工具座標系編號
     * @return 錯誤碼
     */
    public int LaserTrackingTrackOnOff(int OnOff, int coordId)

激光尋位-固定反向
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 激光尋位-固定反向
     * @param [in] direction 0-x+ 1-x- 2-y+ 3-y- 4-z+ 5-z-
     * @param [in] vel 速度 單位%
     * @param [in] distance 最大尋位距離 單位mm
     * @param [in] timeout 尋位超時時間 單位ms
     * @param [in] posSensorNum 激光標定的工具座標編號
     * @return 錯誤碼
     */
    public int LaserTrackingSearchStart_xyz(int direction, int vel, int distance, int timeout, int posSensorNum)
    
激光尋位-任意方向
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 激光尋位-任意方向
     * @param [in] directionPoint 尋位輸入的點的xyz左邊
     * @param [in] vel 速度 單位%
     * @param [in] distance 最大尋位距離 單位mm
     * @param [in] timeout 尋位超時時間 單位ms
     * @param [in] posSensorNum 激光標定的工具座標編號
     * @return 錯誤碼
     */
    public int LaserTrackingSearchStart_point(DescTran directionPoint, int vel, int distance, int timeout, int posSensorNum)
   
激光尋位結束
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
   :linenos:

   /**
    * @brief  激光尋位結束
    * @return 錯誤碼
    */
    public int LaserTrackingSearchStop()

激光IP配置
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
   :linenos:

    /**
     * @brief 激光IP配置
     * @param [in] ip 激光外設的ip地址
     * @param [in] port 激光外設的端口號
     * @return 錯誤碼
     */
    public int LaserTrackingSensorConfig(String ip, int port)

激光外設採樣週期配置
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 激光外設採樣週期配置
     * @param [in] period 激光外設採樣週期 單位ms
     * @return 錯誤碼
     */
    public int LaserTrackingSensorSamplePeriod(int period)

激光外設驅動加載
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 激光外設驅動加載
     * @param [in] type 激光外設驅動的協議類型 101-睿牛 102-創想 103-全視 104-同舟 105-奧太
     * @return 錯誤碼
     */
    public int LoadPosSensorDriver(int type)

激光外設驅動卸載
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 激光外設驅動卸載
     * @return 錯誤碼
     */
    public int UnLoadPosSensorDriver()

激光焊縫軌跡記錄
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 激光焊縫軌跡記錄
     * @param [in] status 0-停止記錄 1-實時跟蹤  2-開始記錄
     * @param [in] delayTime 延時時間 單位ms
     * @return 錯誤碼
     */
    public int LaserSensorRecord1(int status, int delayTime)

激光焊縫軌跡復現
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 激光焊縫軌跡復現
     * @param [in] delayTime 延時時間 單位ms
     * @param [in] speed 速度 單位%
     * @return 錯誤碼
     */
    public int LaserSensorReplay(int delayTime, double speed)

激光跟蹤復現
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 激光跟蹤復現
     * @return 錯誤碼
     */
    public int MoveLTR()

激光焊縫軌跡復現
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
    * @brief 雷射焊縫軌跡重現
    * @param delayMode 模式 0-延時時間 1-延時距離
    * @param delayTime 延時時間 單位ms
    * @param delayDisExAxisNum 擴展軸編號
    * @param delayDis 延時距離 單位mm
    * @param sensitivePara 補償靈敏係數
    * @param trackMode 定點追蹤類型。0-擴展軸非同步運動；1-機器人
    * @param triggerMode 定點追蹤觸發方式。0-追蹤時長；1-IO
    * @param runTime 機器人定點追蹤時長(s)
    * @param speed 速度 單位%
    * @return 錯誤碼
    */
    public int LaserSensorRecordandReplay(int delayMode, int delayTime, int delayDisExAxisNum, double delayDis, double sensitivePara, int trackMode, int triggerMode, double runTime, double speed)
    
運動到焊縫記錄的起點
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 運動到焊縫記錄的起點
     * @param [in] moveType 0-PTP 1-LIN
     * @param [in] ovl 速度 單位%
     * @return 錯誤碼
     */
    public int MoveToLaserRecordStart(int moveType, double ovl)

運動到焊縫記錄的終點
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 運動到焊縫記錄的終點
     * @param [in] moveType 0-PTP 1-LIN
     * @param [in] ovl 速度 單位%
     * @return 錯誤碼
     */
    public int MoveToLaserRecordEnd(int moveType, double ovl)

運動到激光傳感器尋位點
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 運動到激光傳感器尋位點
     * @param [in] moveFlag 運動類型：0-PTP；1-LIN
     * @param [in] ovl 速度縮放因子，0-100
     * @param [in] dataFlag 焊縫緩存數據選擇：0-執行規劃數據；1-執行記錄數據
     * @param [in] plateType 板材類型：0-波紋板；1-瓦楞板；2-圍欄板；3-油桶；4-波紋甲殼鋼
     * @param [in] trackOffectType 激光傳感器偏移類型：0-不偏移；1-基座標系偏移；2-工具座標系偏移；3-激光傳感器原始數據偏移
     * @param [in] offset 偏移量
     * @return 錯誤碼
     */
    public int MoveToLaserSeamPos(int moveFlag, double ovl, int dataFlag, int plateType, int trackOffectType, DescPose offset)
    
獲取激光傳感器尋位點座標信息
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 獲取激光傳感器尋位點座標信息
     * @param [in] trackOffectType 激光傳感器偏移類型：0-不偏移；1-基座標系偏移；2-工具座標系偏移；3-激光傳感器原始數據偏移
     * @param [in] offset 偏移量
     * @param [out] jPos 關節位置[°]
     * @param [out] descPos 笛卡爾位置[mm]
     * @param [out] tool 工具座標系
     * @param [out] user 工件座標系
     * @param [out] exaxis 擴展軸位置[mm]
     * @return 錯誤碼
     */
    public int GetLaserSeamPos(int trackOffectType, DescPose offset, JointPos jPos, DescPose descPos, int[] tool, int[] user, ExaxisPos exaxis)

激光外設傳感器參數配置及調試代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void testLaserConfig(Robot robot)
    {
        robot.LaserTrackingSensorConfig("192.168.58.20", 5020);

        robot.LaserTrackingSensorSamplePeriod(20);

        robot.LoadPosSensorDriver(101);
        robot.LaserTrackingLaserOnOff(0,0);

        robot.Sleep(3000);

        robot.LaserTrackingLaserOnOff(1, 0);

        robot.CloseRPC();
    }

激光軌跡掃描及軌跡復現的代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void testLaserRecordAndReplay(Robot robot)
    {
        //上傳並加載開放協議文件
        robot.OpenLuaUpload("D://zUP/CtrlDev_laser_ruiniu-0117.lua");
        robot.Sleep(2000);
        robot.SetCtrlOpenLUAName(0, "CtrlDev_laser_ruiniu-0117.lua");
        robot.UnloadCtrlOpenLUA(0);
        robot.LoadCtrlOpenLUA(0);
        robot.Sleep(8000);

        for (int i=0;i<10;++i){
            JointPos startjointPos=new JointPos(56.205, -117.951, 141.872, -118.149, -94.217, -122.176);
            DescPose startdescPose=new DescPose(-97.552, -282.855, 26.675, 174.182, -1.338, -91.707);
            ExaxisPos exaxisPos=new ExaxisPos(0, 0, 0, 0);
            DescPose offdese=new DescPose(0, 0, 0, 0, 0, 0);
            robot.MoveL(startjointPos, startdescPose, 1, 0, 100, 100, 100, -1, 0,exaxisPos, 0, 0, offdese, 0,1, 1);

            robot.LaserSensorRecord1(2, 10);

            JointPos endjointPos=new JointPos(68.809, -87.100, 121.120, -127.233, -95.038, -109.555);
            DescPose enddescPose=new DescPose(-103.555, -464.234, 13.076, 174.179, -1.344, -91.709);
            robot.MoveL(endjointPos, enddescPose, 1, 0, 50, 100, 100, -1,0, exaxisPos, 0, 0, offdese, 0,1, 1);

            robot.LaserSensorRecord1(0, 10);

            robot.MoveToLaserRecordStart(1, 30);

            robot.LaserSensorReplay(10, 100);

            robot.MoveLTR();

            robot.LaserSensorRecord1(0, 10);
        }

        robot.CloseRPC();
    }

激光尋位及實時跟蹤的代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void testLasertrack(Robot robot)
    {
        //上傳並加載開放協議文件
        robot.OpenLuaUpload("D://zUP/CtrlDev_laser_ruiniu-0117.lua");
        robot.Sleep(2000);
        robot.SetCtrlOpenLUAName(0, "CtrlDev_laser_ruiniu-0117.lua");
        robot.UnloadCtrlOpenLUA(0);
        robot.LoadCtrlOpenLUA(0);
        robot.Sleep(8000);
        for(int i=0;i<10;++i){
            JointPos startjointPos=new JointPos(56.205, -117.951, 141.872, -118.149, -94.217, -122.176);
            DescPose startdescPose=new DescPose(-97.552, -282.855, 26.675, 174.182, -1.338, -91.707);
            ExaxisPos exaxisPos=new ExaxisPos(0, 0, 0, 0);
            DescPose offdese=new DescPose(0, 0, 0, 0, 0, 0);
            DescTran directionPoint=new DescTran();
            robot.MoveL(startjointPos, startdescPose, 1, 0, 100, 100, 100, -1, 0,exaxisPos, 0, 0, offdese, 0,1, 1);

            robot.LaserTrackingSearchStart_xyz(3, 100, 300, 1000, 3);
            robot.LaserTrackingSearchStop();

            //robot.GetRobotTeachingPoint(name, data);
            robot.MoveToLaserSeamPos(1, 30, 0, 0, 0, offdese);
            //printf("%f, %f, %f,%f, %f, %f,%f, %f, %f,%f, %f, %f\n", data[0], data[1], data[2], data[3], data[4], data[5], data[6], data[7], data[8], data[9], data[10], data[11]);

            robot.LaserTrackingTrackOnOff(1, 3);
            //robot.LaserTrackingTrackOn(3);
            JointPos endjointPos=new JointPos(68.809,-87.100,121.120,-127.233,-95.038,-109.555);
            DescPose enddescPose=new DescPose(-103.555,-464.234,13.076,174.179,-1.344,-91.709);
            robot.MoveL(endjointPos, enddescPose, 1, 0, 20, 100, 100, -1, 0,exaxisPos, 0, 0, offdese, 0,1, 1);

            robot.LaserTrackingTrackOnOff(0, 3);
            System.out.println("當前是第"+(i+1)+"次");
        }
        robot.CloseRPC();
    }

雷射記錄復現+常規擺動代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void TestLaserReproduceNormalWeave(Robot robot)
    {
        JointPos startjointPos = new JointPos(68.930, -70.217, -121.821, -75.522, 91.216, 137.289);
        DescPose startdescPose = new DescPose(216.097, 304.517, 34.164, -3.871, 0.792, 132.864);
        JointPos endjointPos = new JointPos(58.092, -78.843, -115.569, -73.420, 91.662, 126.457);
        DescPose enddescPose = new DescPose(296.276, 307.453, 34.803, -3.868, 0.783, 132.864);
        DescPose offdese = new DescPose(0, 0, 0, 0, 0, 0);
        ExaxisPos exaxis0Pos = new ExaxisPos(0, 174.957, 0, 0);
        ExaxisPos exaxis1Pos = new ExaxisPos(0, 105.003, 0, 0);

        robot.Sleep(1000);

        // MoveL 到起始位置（擴展軸 0,174.957,0,0）
        int rtn = robot.MoveL(startjointPos, startdescPose, 5, 0, 100, 100, 100, -1, 0, exaxis0Pos, 0, 0, offdese, 100, 0, 0, 10);
        System.out.printf("MoveL start: %d\n", rtn);

        // 開始雷射記錄
        rtn = robot.LaserSensorRecord1(2, 10);
        System.out.printf("LaserSensorRecord start: %d\n", rtn);

        // MoveL 到結束位置
        rtn = robot.MoveL(endjointPos, enddescPose, 5, 0, 100, 100, 100, -1, 0, exaxis0Pos, 0, 0, offdese, 100, 0, 0, 10);
        System.out.printf("MoveL end: %d\n", rtn);

        // 停止雷射記錄
        rtn = robot.LaserSensorRecord1(0, 10);
        System.out.printf("LaserSensorRecord stop: %d\n", rtn);

        // MoveL 返回起始位置
        rtn = robot.MoveL(startjointPos, startdescPose, 5, 0, 100, 100, 100, -1, 0, exaxis0Pos, 0, 0, offdese, 100, 0, 0, 10);
        System.out.printf("MoveL back: %d\n", rtn);

        // LIN 移動到雷射記錄焊縫起始點
        rtn = robot.MoveToLaserRecordStart(1, 30);
        System.out.printf("MoveToLaserRecordStart: %d\n", rtn);

        // 開始常規擺動
        rtn = robot.WeaveStart(0);
        System.out.printf("WeaveStart: %d\n", rtn);

        // 開始復現記錄
        rtn = robot.LaserSensorRecord1(3, 10);
        System.out.printf("LaserSensorRecord replay: %d\n", rtn);

        // 雷射追蹤復現運動
        rtn = robot.MoveLTR();
        System.out.printf("MoveLTR: %d\n", rtn);

        robot.Sleep(3000);

        // 停止復現記錄
        rtn = robot.LaserSensorRecord1(0, 10);
        System.out.printf("LaserSensorRecord stop: %d\n", rtn);

        // 停止常規擺動
        rtn = robot.WeaveEnd(0);
        System.out.printf("WeaveEnd: %d\n", rtn);

        robot.Sleep(1000);
    }
    
雷射記錄復現 + 擴展軸非同步運動 + 定點擺動代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void TestLaserRecordReplayExaxisWithWave(Robot robot)
    {
        JointPos startjointPos = new JointPos(105.600, -65.393, -93.638, -79.687, 79.175, 134.046);
        DescPose startdescPose = new DescPose(42.376, 533.597, 362.564, -34.957, -0.564, 169.063);
        JointPos endjointPos = new JointPos(105.600, -65.393, -93.638, -79.687, 79.175, 134.046);
        DescPose enddescPose = new DescPose(42.376, 533.597, 362.564, -34.957, -0.564, 169.063);
        DescPose offdese = new DescPose(0, 0, 0, 0, 0, 0);
        ExaxisPos exaxis0Pos = new ExaxisPos(0, 134.296, 0, 0);
        ExaxisPos exaxis1Pos = new ExaxisPos(0, 74.335, 0, 0);
        // MoveJ 到安全點（擴展軸 0,174.957,0,0）
        int rtn = robot.MoveJ(startjointPos, startdescPose, 5, 0, 100, 100, 50, exaxis0Pos, -1, 0, offdese);
        System.out.printf("MoveJ start: %d\n", rtn);

        // 擴展軸非同步移動到起始位置 105.003
        rtn = robot.ExtAxisMove(exaxis1Pos, 50, -1);
        System.out.printf("ExtAxisMove 105.003: %d\n", rtn);

        robot.Sleep(3000);

        // MoveL 到起始點
        rtn = robot.MoveL(endjointPos, enddescPose, 5, 0, 100, 100, 50, -1, 0, exaxis1Pos, 0, 0, offdese, 100, 0, 0, 10);
        System.out.printf("MoveL end: %d\n", rtn);

        // 開始雷射記錄
        rtn = robot.LaserSensorRecord1(2, 10);
        System.out.printf("LaserSensorRecord start: %d\n", rtn);

        // 記錄過程中擴展軸移動到 174.957
        rtn = robot.ExtAxisMove(exaxis0Pos, 50, -1);
        System.out.printf("ExtAxisMove 174.957: %d\n", rtn);

        robot.Sleep(3000);

        // 停止雷射記錄
        rtn = robot.LaserSensorRecord1(0, 10);
        System.out.printf("LaserSensorRecord stop: %d\n", rtn);

        // 擴展軸回到 105.003，MoveL 返回起始點
        rtn = robot.ExtAxisMove(exaxis1Pos, 50, -1);
        System.out.printf("ExtAxisMove back: %d\n", rtn);

        // MoveL 到起始點
        rtn = robot.MoveL(endjointPos, enddescPose, 5, 0, 100, 100, 50, -1, 0, exaxis1Pos, 0, 0, offdese, 100, 0, 0, 10);
        System.out.printf("MoveL back: %d\n", rtn);

        // PTP 移動到雷射記錄焊縫起始點
        rtn = robot.MoveToLaserRecordStart(0, 30);
        System.out.printf("MoveToLaserRecordStart: %d\n", rtn);

        // 開始復現
        rtn = robot.LaserSensorRecord1(3, 10);
        System.out.printf("LaserSensorRecord replay: %d\n", rtn);

        // 開始定點擺動
        DescPose refPoint = new DescPose(49.381, 533.608, 362.556, -34.961, -0.564, 169.062);
        rtn = robot.OriginPointWeaveStart(0, 1, refPoint, 5);
        System.out.printf("OriginPointWeaveStart: %d\n", rtn);

        // 擺動過程中擴展軸移動到 174.957
        rtn = robot.ExtAxisMove(exaxis0Pos, 50, -1);
        System.out.printf("ExtAxisMove replay: %d\n", rtn);

        // 停止擺動
        rtn = robot.OriginPointWeaveEnd();
        System.out.printf("OriginPointWeaveEnd: %d\n", rtn);

        // 停止復現
        rtn = robot.LaserSensorRecord1(0, 10);
        System.out.printf("LaserSensorRecord stop: %d\n", rtn);

        robot.Sleep(1000);
    }

擴展軸與機器人同步進行激光跟蹤的代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void testLasertrackandExitAxis(Robot robot)
    {
        ExaxisPos startexaxisPos =new ExaxisPos( 0,0,0,0 );
        ExaxisPos seamexaxisPos = new ExaxisPos(-10,0,0,0 );
        ExaxisPos endexaxisPos = new ExaxisPos(-30, 0, 0, 0);
        DescPose offdese = new DescPose(0, 0, 0, 0, 0, 0 );
        JointPos seamjointPos=new JointPos(0, 0, 0, 0, 0, 0);
        DescPose seamdescPose=new DescPose(0, 0, 0, 0, 0, 0);

        for(int i =0;i<10;++i) {
            //運動到需要尋位的起始點
            JointPos startjointPos = new JointPos(58.337, -119.628, 146.037, -116.358, -92.224, -117.654);
            DescPose startdescPose = new DescPose(-53.375, -255.363, 0.919, 178.054, 1.077, -94.026);
            robot.ExtAxisSyncMoveJ(startjointPos, startdescPose, 1, 0, 100, 100, 100, startexaxisPos, -1, 0, offdese);

            System.out.println("11111");
            //沿着-y方向開始尋位
            int ret = robot.LaserTrackingSearchStart_xyz(3, 100, 300, 1000, 2);
            robot.LaserTrackingSearchStop();
            System.out.println("2222");
            int[] tool = new int[1];
            int[] user = new int[1];
            robot.GetLaserSeamPos(0, offdese, seamjointPos, seamdescPose, tool, user, startexaxisPos);
            System.out.println(seamjointPos.J1 + ", " + seamjointPos.J2 + ", " +
                    seamjointPos.J3 + ", " + seamjointPos.J4 + ", " +
                    seamjointPos.J5 + ", " + seamjointPos.J6 + ", " +
                    seamdescPose.tran.x + ", " + seamdescPose.tran.y + ", " +
                    seamdescPose.tran.z + ", " + seamdescPose.rpy.rx + ", " +
                    seamdescPose.rpy.ry + ", " + seamdescPose.rpy.rz);
            //如果尋位成功
            if (ret == 0) {
                //機器人和擴展軸同步運動到尋位點
                robot.ExtAxisSyncMoveJ(seamjointPos, seamdescPose, 1, 0, 100, 100, 100, seamexaxisPos, -1, 0, offdese);

                //開始沿着尋位點進行激光跟蹤並與擴展軸同步運動
                System.out.println("3333");
                robot.LaserTrackingTrackOnOff(1, 2);
                JointPos endjointPos = new JointPos(70.580, -90.918, 126.593, -125.154, -92.162, -105.403);
                DescPose enddescPose = new DescPose(-53.375, -419.020, 0.920, 178.054, 1.076, -94.026);
                robot.ExtAxisSyncMoveL(endjointPos, enddescPose, 1, 0, 20, 100, 100, -1, endexaxisPos, 0, offdese);
                ;
                //停止跟蹤
                robot.LaserTrackingTrackOnOff(0, 2);
                System.out.println("44444");
            }
            System.out.println("當前運行次數爲:"+i);
        }
        robot.CloseRPC();
    }

末端透傳功能打開關閉SDK接口
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 開啟末端通用透傳功能
    * @param 使能，0-關閉，1-開啟
    * @return 錯誤碼
    */
    public int SetAxleGenComEnable(int mode)

末端透傳功能非週期數據收發SDK接口
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 末端發送非週期數據並等待應答
    * @param lenSnd 發送的長度
    * @param sndBuff 發送數據
    * @param lenRcv 選擇接受的長度
    * @param [out] rcvData 應答的數據
    * @return 錯誤碼
    */
    public int SndRcvAxleGenComCmdData(int lenSnd, int[] sndBuff, int lenRcv, int[] rcvData)
    
基於末端透傳功能倍益康艾灸頭非週期數據通訊代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void testAxleGenCom(Robot robot) {
    int[] led_on = {0xAB, 0xBA, 0x12, 0x01, 0x01, 0x79};
    int[] led_off = {0xAB, 0xBA, 0x12, 0x01, 0x00, 0x78};
    int[] version = {0xAB, 0xBA, 0x11, 0x00, 0x76};
    int[] state = {0xAB, 0xBA, 0x1B, 0x01, 0xAA, 0x2B};

    int[] rcvdata = new int[16];
    int ret = 0;
    int cnt = 1;

    JointPos p1Joint = new JointPos(88.708, -86.178, 140.989, -141.825, -89.162, -49.879);
    DescPose p1Desc = new DescPose(188.007, -377.850, 260.207, 178.715, 2.823, -131.466);

    JointPos p2Joint = new JointPos(112.131, -75.554, 126.989, -139.027, -88.044, -26.477);
    DescPose p2Desc = new DescPose(368.003, -377.848, 260.211, 178.715, 2.823, -131.465);

    ExaxisPos exaxisPos = new ExaxisPos(0, 0, 0, 0);
    DescPose offdese = new DescPose(0, 0, 0, 0, 0, 0);

    // 開啟末端透傳功能
    robot.SetAxleGenComEnable(1);
    robot.SetAxleLuaEnable(1);

    while (cnt <= 10000) {
        // 讀取版本號
        ret = robot.SndRcvAxleGenComCmdData(5, version, 10, rcvdata);
        if (ret == 0) {
            System.out.printf(" hard version : %d,hard code:%d, soft version:%d %d, soft code:%d \n",
                    rcvdata[4], rcvdata[5], rcvdata[6], rcvdata[7], rcvdata[8]);
        } else {
            System.out.println("SndRcvAxleGenComCmdData version fail: " + ret);
            break;
        }
        robot.Sleep(1000);

        // 讀取艾灸頭在位狀態
        ret = robot.SndRcvAxleGenComCmdData(6, state, 6, rcvdata);
        if (ret == 0) {
            System.out.printf(" state : %d \n", rcvdata[4]);
        }
        robot.Sleep(1000);

        // 開啟艾灸頭激光
        ret = robot.SndRcvAxleGenComCmdData(6, led_on, 6, rcvdata);
        if (ret == 0) {
            System.out.printf("led on rcv data is: %d, %d, %d, %d, %d, %d\n",
                    rcvdata[0], rcvdata[1], rcvdata[2], rcvdata[3], rcvdata[4], rcvdata[5]);
        }
        robot.MoveJ(p1Joint, p1Desc, 0, 0, 100.0, 100.0, 100.0, exaxisPos, -1.0, 0, offdese);
        robot.Sleep(4000);

        // 關閉艾灸頭激光
        ret = robot.SndRcvAxleGenComCmdData(6, led_off, 6, rcvdata);
        if (ret == 0) {
            System.out.printf("led off rcv data is: %d, %d, %d, %d, %d, %d \n",
                    rcvdata[0], rcvdata[1], rcvdata[2], rcvdata[3], rcvdata[4], rcvdata[5]);
        }
        robot.MoveJ(p2Joint, p2Desc, 0, 0, 100.0, 100.0, 100.0, exaxisPos, -1.0, 0, offdese);
        robot.Sleep(1000);

        System.out.println("***********************complete No. " + cnt + " SDK test*****************************");
        cnt++;
    }
    }  
    
下載開放協議Lua文件
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 下載開放協議Lua文件
    * @param fileName 開放協議文件名稱“CtrlDev_XXX.lua”
    * @param savePath 開放協議保存文件路徑
    * @return 錯誤碼
    */
    public int OpenLuaDownload(string fileName, string savePath)

刪除開放協議Lua文件
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: Java
    :linenos:

    /**
    * @brief 刪除開放協議Lua文件
    * @param [in] fileName 要刪除的開放協議lua文件名“CtrlDev_XXX.lua”
    * @return 錯誤碼
    */
    public int OpenLuaDelete(string fileName)
        
刪除所有開放協議Lua文件
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: Java
    :linenos:

    /**
    * @brief 刪除所有開放協議Lua文件
    * @return 錯誤碼
    */
    public int AllOpenLuaDelete()

控制器外設開放協議上傳下載刪除代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: Java
    :linenos:

    public static int TestCtrlOpenLuaOperate(Robot robot) {
        int rtn;
        rtn = robot.OpenLuaUpload("D://zUP/openlua/CtrlDev_WELDING_A.lua");
        System.out.println("OpenLuaUpload rtn is " + rtn);
        rtn = robot.OpenLuaUpload("D://zUP/openlua/CtrlDev_SWDPOLISH.lua");
        System.out.println("OpenLuaUpload rtn is " + rtn);
        rtn = robot.OpenLuaDownload("CtrlDev_WELDING_A.lua", "D://zDOWN/");
        System.out.println("OpenLuaDownload rtn is " + rtn);
        rtn = robot.OpenLuaDownload("CtrlDev_SWDPOLISH.lua", "D://zDOWN/");
        System.out.println("OpenLuaDownload rtn is " + rtn);

        rtn = robot.SetCtrlOpenLUAName(0, "CtrlDev_WELDING_A.lua");
        System.out.println("SetCtrlOpenLUAName rtn is " + rtn);
        rtn = robot.SetCtrlOpenLUAName(1, "CtrlDev_SWDPOLISH.lua");
        System.out.println("SetCtrlOpenLUAName rtn is " + rtn);

        String[] names = new String[4];
        rtn = robot.GetCtrlOpenLUAName(names);
        System.out.println("GetCtrlOpenLUAName rtn is " + rtn + ", names: " +
                names[0] + ", " + names[1] + ", " + names[2] + ", " + names[3]);

        rtn = robot.LoadCtrlOpenLUA(1);
        System.out.println("LoadCtrlOpenLUA rtn is " + rtn);
        robot.Sleep(2000);
        rtn = robot.UnloadCtrlOpenLUA(1);
        System.out.println("UnloadCtrlOpenLUA rtn is " + rtn);

        rtn = robot.OpenLuaDelete("CtrlDev_WELDING_A.lua");
        System.out.println("OpenLuaDelete rtn is " + rtn);
        rtn = robot.AllOpenLuaDelete();
        System.out.println("AllOpenLuaDelete rtn is " + rtn);

        robot.Sleep(1000);
        return 0;
    }

控制靈巧手運動
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: Java
    :linenos:

    /**
    * @brief 控制靈巧手運動
    * @param idstart 起始從站號
    * @param slaveNum 數量
    * @param pos 位置陣列，長度16，範圍(-360~360)
    * @param speed 速度百分比陣列，長度16，範圍[0~100]
    * @param force 力矩百分比陣列，長度16，範圍[0~100]
    * @param max_time 最大等待時間，範圍[0~30000]，單位ms
    * @return 錯誤碼
    */
    public int SetDexterousHandsMove(int idstart, int slaveNum, double[] pos, int[] speed, int[] force, int max_time) 
        
控制靈巧手復位激活
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: Java
    :linenos:

    /**
    * @brief 控制靈巧手復位激活
    * @param id 從站號
    * @param act 0-復位 1-激活
    * @return 錯誤碼
    */
    public int SetDexterousHandsAct(int id, int act)
            
清除靈巧手錯誤
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: Java
    :linenos:

    /**
    * @brief 清除靈巧手錯誤
    * @return 錯誤碼
    */
    public int ClearDexterousHandsError()
                
設置啟用靈巧手動作控制功能
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: Java
    :linenos:

    /**
    * @brief 設置啟用靈巧手動作控制功能
    * @param id 靈巧手從站編號
    * @param func 功能陣列，長度為32，Bit0-夾持觸發、Bit1-夾爪初始化、Bit2-位置設置、Bit3-速度設置、Bit4-力矩設置、Bit6-讀夾爪狀態、Bit7-讀初始化狀態、Bit8-讀故障碼、Bit9-讀位置、Bit10-讀速度、Bit11-讀力矩、Bit12-旋轉圈數設置、Bit13-旋轉速度設置、Bit14-旋轉力矩設置、Bit15-讀旋轉夾爪狀態、Bit16-讀旋轉初始化狀態、Bit17-讀旋轉圈數、Bit18-讀旋轉速度、Bit19-讀旋轉力矩、Bit20-多軸同步運動設置、Bit21-故障清除指令、Bit22-單軸運行狀態、Bit23-所有軸運行狀態
    * @return 錯誤碼
    */
    public int SetDexterousHandsFunc(int id, int[] func)
                    
獲取啟用靈巧手動作控制功能
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: Java
    :linenos:

    /**
    * @brief 獲取啟用靈巧手動作控制功能
    * @param id 靈巧手設備編號
    * @param func 輸出參數陣列，長度為32，Bit0-夾持觸發、Bit1-夾爪初始化、Bit2-位置設置、Bit3-速度設置、Bit4-力矩設置、Bit6-讀夾爪狀態、Bit7-讀初始化狀態、Bit8-讀故障碼、Bit9-讀位置、Bit10-讀速度、Bit11-讀力矩、Bit12-旋轉圈數設置、Bit13-旋轉速度設置、Bit14-旋轉力矩設置、Bit15-讀旋轉夾爪狀態、Bit16-讀旋轉初始化狀態、Bit17-讀旋轉圈數、Bit18-讀旋轉速度、Bit19-讀旋轉力矩、Bit20-多軸同步運動設置、Bit21-故障清除指令、Bit22-單軸運行狀態、Bit23-所有軸運行狀態
    * @return 錯誤碼
    */
    public int GetDexterousHandsFunc(int id, int[] func)
                    
末端靈巧手配置及運動代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: Java
    :linenos:

    public static int TestDexterousHands(Robot robot) {
        int id = 1;
        int slaveNum = 4;
        int max_time = 8000;
        int[] speed = new int[16]; 
        int[] force = new int[16]; 

        robot.LoggerInit(FrLogType.DIRECT, FrLogLevel.INFO, "D://log", 10, 10);
        for (int i = 0; i < 16; i++) {
            force[i] = (i < 4) ? 50 : 0;
        }

        final double[] pos = new double[16];

        JointPos j1 = new JointPos(-91.876, -85.920, 109.279, -86.239, -96.664, -28.563);
        JointPos j2 = new JointPos(-40.954, -85.920, 109.279, -86.239, -96.664, -28.563);
        ExaxisPos epos = new ExaxisPos(0, 0, 0, 0);
        DescPose offset_pos = new DescPose(0, 0, 0, 0, 0, 0);

        int ret = robot.ClearDexterousHandsError();
        System.out.println("ClearDexterousHandsError -> " + ret);

        int[] setFunc = new int[32];
        setFunc[2] = 1;
        setFunc[4] = 1;
        setFunc[9] = 1;
        setFunc[10] = 1;
        setFunc[11] = 1;
        setFunc[22] = 1;

        ret = robot.SetDexterousHandsFunc(id, setFunc);

        int[] getFunc = new int[32];
        ret = robot.GetDexterousHandsFunc(id, getFunc);
        System.out.println("GetDexterousHandsFunc -> " + ret);
        if (ret == 0) {
            for (int i = 0; i < getFunc.length; i++) {
                System.out.print("  [" + i + "]=" + getFunc[i]);
                if ((i + 1) % 8 == 0) {
                    System.out.println();
                } else if (i < getFunc.length - 1) {
                    System.out.print(", ");
                }
            }
            if (getFunc.length % 8 != 0) {
                System.out.println();
            }
        }

        ret = robot.SetDexterousHandsAct(id, 1);
        if (ret != 0) {
            return ret;
        }

        setPositions(pos, 20, 20, 20, 20);
        ret = robot.SetDexterousHandsMove(id, slaveNum, pos, speed, force, max_time);
        robot.Sleep(5000);
        
        for (int iteration = 1; iteration <= 10; iteration++) {
            robot.MoveJ(j1, 0, 0, 100, 100, 100, epos, -1, 0, offset_pos);

            setPositions(pos, 10, 10, 10, 10);
            ret = robot.SetDexterousHandsMove(id, slaveNum, pos, speed, force, max_time);
            robot.Sleep(1000);

            robot.MoveJ(j2, 0, 0, 100, 100, 100, epos, -1, 0, offset_pos);
            setPositions(pos, 50, 50, 50, 50);
            ret = robot.SetDexterousHandsMove(id, slaveNum, pos, speed, force, max_time);
            robot.Sleep(1000);
        }
        return 0;
    }    

設置啟用末端吸盤動作控制功能碼
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 設置啟用末端吸盤動作控制功能碼
    * @param [in] id 站號
    * @param [in] func 功能碼數組，長度16，下標0~15對應Bit0~Bit15：
    * 0-吸盤初始化；1-設置通道一最大真空度；2-設置通道一最小真空度；
    * 3-設置通道二最大真空度；4-設置通道二最小真空度；5-讀通道一狀態；6-讀通道二狀態；
    * 7-讀初始化狀態；8-讀故障碼；9-讀通道一實際真空度；10-讀通道二實際真空度；
    * 11-通道一控制使能；12-通道二控制使能；
    * 每項 0-不啟用；1-啟用
    * @return 錯誤碼
    */
    public int SetAxleSuckerFunc(int id, int[] func)

獲取末端吸盤動作控制功能碼
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 獲取末端吸盤動作控制功能碼
    * @param [in] id 站號
    * @param [out] func 功能碼數組，長度16，下標0~15對應Bit0~Bit15，含義同 SetAxleSuckerFunc
    * @return 錯誤碼
    */
    public int GetAxleSuckerFunc(int id, int[] func)

設置末端吸盤控制參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 設置末端吸盤控制參數
    * @param [in] id 站號
    * @param [in] channel 通道使能，長度4：channel[0]=1-使能，0-不使能（下標0-3對應通道1-通道4）
    * @param [in] minPress 最小真空度，長度4
    * @param [in] maxPress 最大真空度（吸盤錯誤碼），長度4
    * @param [in] time 超時時間(ms)
    * @return 錯誤碼
    */
    public int SetAxleSuckerCtrl(int id, int[] channel, int[] minPress, int[] maxPress, int time)

激活/復位吸盤
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 激活/復位吸盤
    * @param [in] id 站號
    * @param [in] act 1-激活；0-復位
    * @return 錯誤碼
    */
    public int SetAxleSuckerAct(int id, int act)

獲取末端吸盤狀態
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 獲取末端吸盤狀態
    * @param [in] channel 吸盤通道；0-3（對應通道1-通道4）
    * @param [out] enable 激活狀態
    * @param [out] done 吸附完成狀態
    * @param [out] vacuumValue 真空度
    * @param [out] error 吸盤錯誤碼
    * @return 錯誤碼
    */
    public int GetAxleSuckerState(int channel, int[] enable, int[] done, int[] vacuumValue, int[] error)

等待末端吸盤吸附完成信號
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 等待末端吸盤吸附完成信號
    * @param [in] channel 吸盤通道；0-3（對應通道1-通道4）
    * @param [in] timeout 超時時間(ms)，-1 表示永遠等待
    * @param [in] state 狀態：0-未吸附物體；1-吸附物體；2-物體脫落
    * @param [in] strategy 超時策略：0-報錯停止；1-繼續運行
    * @return 錯誤碼
    */
    public int WaitAxleSuckerState(int channel, int timeout, int state, int strategy)

末端吸盤接口代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void TestAxleSucker(Robot robot)
    {
        JointPos j1 = new JointPos(168.610, -49.414, 19.171, -59.520, -90.466, -9.516);
        JointPos j2 = new JointPos(168.610, -53.606, 31.351, -67.508, -90.466, -9.516);
        DescPose d1 = new DescPose(725.139, -42.866, 573.293, 179.690, -0.420, -91.872);
        DescPose d2 = new DescPose(725.147, -42.866, 543.279, 179.689, -0.421, -91.872);
        ExaxisPos ex = new ExaxisPos(0.0, 0.0, 0.0, 0.0);
        DescPose zeroOff = new DescPose(0.0, 0.0, 0.0, 0.0, 0.0, 0.0);

        int rtn;
        int id = 1;                                 // 站號

        // 末端設備使能：使能末端吸盤，並回讀確認（不傳吸盤參數時仍按原四參數下發）
        int[] forceEn = new int[]{0};
        int[] gripEn = new int[]{0};
        int[] ioEn = new int[]{0};
        int[] dexEn = new int[]{0};
        int[] suckEn = new int[]{0};
        rtn = robot.GetAxleLuaEnableDeviceType(forceEn, gripEn, ioEn, dexEn, suckEn);
        System.out.println("GetAxleLuaEnableDeviceType rtn=" + rtn + ", force=" + forceEn[0]
                + ", gripper=" + gripEn[0] + ", io=" + ioEn[0]
                + ", dexhand=" + dexEn[0] + ", sucker=" + suckEn[0]);

        rtn = robot.SetAxleLuaEnableDeviceType(forceEn[0], gripEn[0], ioEn[0], dexEn[0], 1);
        System.out.println("SetAxleLuaEnableDeviceType(sucker=1): " + rtn);

        rtn = robot.GetAxleLuaEnableDeviceType(forceEn, gripEn, ioEn, dexEn, suckEn);
        System.out.println("GetAxleLuaEnableDeviceType(after set) rtn=" + rtn + ", sucker=" + suckEn[0]);

        int[] forceArr = new int[8];
        int[] gripperArr = new int[8];
        int[] ioArr = new int[8];
        int[] dexArr = new int[8];
        int[] suckArr = new int[8];
        rtn = robot.GetAxleLuaEnableDevice(forceArr, gripperArr, ioArr, dexArr, suckArr);
        System.out.println("GetAxleLuaEnableDevice rtn=" + rtn + ", sucker=" + Arrays.toString(suckArr));

        // 功能碼數組 func[0]~func[12] 對應 Bit0~Bit12，全部啟用
        // 其中 func[11]=Bit11-通道一控制使能，func[12]=Bit12-通道二控制使能
        int[] suckerFunc = new int[16];
        for (int i = 0; i <= 12; i++)
        {
            suckerFunc[i] = 1;
        }
        rtn = robot.SetAxleSuckerFunc(id, suckerFunc);
        System.out.println("SetAxleSuckerFunc: " + rtn);

        // 讀回16項功能碼：func[11]/func[12] 為通道一/通道二控制使能
        int[] funcValue = new int[16];
        rtn = robot.GetAxleSuckerFunc(id, funcValue);
        System.out.println("GetAxleSuckerFunc rtn=" + rtn + ", value=" + Arrays.toString(funcValue));

        rtn = robot.SetAxleSuckerAct(id, 0);        // 0-復位
        System.out.println("SetAxleSuckerAct(0): " + rtn);

        rtn = robot.SetAxleSuckerAct(id, 1);        // 1-激活
        System.out.println("SetAxleSuckerAct(1): " + rtn);

        robot.Sleep(2000);
        rtn = robot.MoveL(j2, d2, 0, 0, 100, 100, 100, -1, 0, ex, 0, 0, zeroOff, 100, 0, 0, 10);
        System.out.println("moveL errcode:" + rtn);

        int[] channel = new int[]{1, 1, 0, 0};       // 1-使能；0-不使能
        int[] minPress = new int[]{60, 60, 0, 0};    // 最小真空度
        int[] maxPress = new int[]{70, 70, 0, 0};    // 最大真空度
        rtn = robot.SetAxleSuckerCtrl(id, channel, minPress, maxPress, 6000);
        System.out.println("SetAxleSuckerCtrl: " + rtn);

        // 等待通道1(channel=0)吸附物體：
        rtn = robot.WaitAxleSuckerState(0, 6000, 1, 0);
        // 等待通道2(channel=1)吸附物體：
        rtn = robot.WaitAxleSuckerState(1, 6000, 1, 0);
        System.out.println("WaitAxleSuckerState: " + rtn);

        int count = 10;
        for (int i = 0; i < count; i++)
        {
            // channel 0~3 依次對應通道1~通道4，這裡打印前兩個通道的數據
            for (int ch = 0; ch < 2; ch++)
            {
                int[] enable = new int[]{0};
                int[] done = new int[]{0};
                int[] vacuumValue = new int[]{0};
                int[] error = new int[]{0};
                rtn = robot.GetAxleSuckerState(ch, enable, done, vacuumValue, error);
                System.out.println("[" + (i + 1) + "/" + count + "] 通道" + (ch + 1)
                        + "(channel=" + ch + ") rtn=" + rtn
                        + ", enable=" + enable[0] + ", done=" + done[0]
                        + ", vacuumValue=" + vacuumValue[0] + ", error=" + error[0]);
            }
            robot.Sleep(500);
            System.out.println("00000: " + rtn);
        }
        System.out.println("11111111: " + rtn);
        rtn = robot.MoveL(j1, d1, 0, 0, 100, 100, 100, -1, 0, ex, 0, 0, zeroOff, 100, 0, 0, 10);
        System.out.println("moveL errcode:" + rtn);

        // 等待結束後關閉通道：channel 原值為 {1,1,0,0}(使能)，必須重新賦值為全關
        channel = new int[]{0, 0, 0, 0};
        rtn = robot.SetAxleSuckerCtrl(id, channel, minPress, maxPress, 8000);
        System.out.println("SetAxleSuckerCtrl(等待後關閉通道): " + rtn);

        // 等待通道1(channel=0)釋放物體：
        rtn = robot.WaitAxleSuckerState(0, 6000, 0, 0);
        // 等待通道2(channel=1)釋放物體：
        rtn = robot.WaitAxleSuckerState(1, 6000, 0, 0);
        System.out.println("WaitAxleSuckerState: " + rtn);
    }    