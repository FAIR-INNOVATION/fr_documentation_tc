其他接口
================

.. toctree:: 
    :maxdepth: 5

獲取SSH公鑰
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    /** 
    * @brief 獲取SSH公鑰 
    * @param [out] keygen 公鑰
    * @return 錯誤碼 
    */
    int GetSSHKeygen(ref string keygen);

下發SCP指令
+++++++++++++++++++++++++++++
.. versionadded:: C#SDK-V1.1.4  Web-3.8.3
    
.. code-block:: c#
    :linenos:

    /**
    * @brief 下發SCP指令
    * @param [in] mode 0-上傳（上位機->控制器），1-下載（控制器->上位機）
    * @param [in] sshname 上位機用戶名
    * @param [in] sship 上位機ip地址
    * @param [in] usr_file_url 上位機文件路徑
    * @param [in] robot_file_url 機器人控制器文件路徑
    * @return 錯誤碼
    */
    int SetSSHScpCmd(int mode, string sshname, string sship, string usr_file_url, string robot_file_url);

計算指定路徑下文件的MD5值
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    /** 
    * @brief 計算指定路徑下文件的MD5值 
    * @param [in] file_path 文件路徑包含文件名，默認Traj文件夾路徑爲:"/fruser/traj/",如"/fruser/traj/trajHelix_aima_1.txt"
    * @param [out] md5 文件MD5值
    * @return 錯誤碼 
    */
    int ComputeFileMD5(string file_path, ref string md5);

機器人SSH、MD5指令代碼示例
+++++++++++++++++++++++++++++
.. versionadded:: C#SDK-V1.1.4  Web-3.8.3
    
.. code-block:: c#
    :linenos:

    private void button46_Click(object sender, EventArgs e)
    {
        string file_path = "/fruser/airlab.lua";
        string md5 = "";
        byte emerg_state = 0;
        byte si0_state = 0;
        byte si1_state = 0;
        int sdk_com_state = 0;

        string ssh_keygen = "";
        int retval = robot.GetSSHKeygen(ref ssh_keygen);
        Console.WriteLine("GetSSHKeygen retval is: {0}", retval);
        Console.WriteLine("ssh key is: {0}", ssh_keygen);

        string ssh_name = "fr";
        string ssh_ip = "192.168.58.45";
        string ssh_route = "/home/fr";
        string ssh_robot_url = "/root/robot/dhpara.config";
        retval = robot.SetSSHScpCmd(1, ssh_name, ssh_ip, ssh_route, ssh_robot_url);
        Console.WriteLine("SetSSHScpCmd retval is: {0}", retval);
        Console.WriteLine("robot url is: {0}", ssh_robot_url);

        robot.ComputeFileMD5(file_path, ref md5);
        Console.WriteLine("md5 is: {0}", md5);
    }

設置機器人 20004 端口反饋週期
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    /**
    * @brief 設置機器人 20004 端口反饋週期
    * @param [in] period 機器人 20004 端口反饋週期(ms)
    * @return 錯誤碼
    */
    int SetRobotRealtimeStateSamplePeriod(int period);

獲取機器人 20004 端口反饋週期
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    /**
    * @brief 獲取機器人 20004 端口反饋週期
    * @param [out] period 機器人 20004 端口反饋週期(ms)
    * @return 錯誤碼
    */
    int GetRobotRealtimeStateSamplePeriod((ref int period);   

機器人20004端口狀態反饋週期配置代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    private void button47_Click(object sender, EventArgs e)
    {
        robot.SetRobotRealtimeStateSamplePeriod(10);
        int getPeriod = 0;
        robot.GetRobotRealtimeStateSamplePeriod(ref getPeriod);
        Console.WriteLine("period is {0}", getPeriod);
        Thread.Sleep(1000);
    }

機器人軟件升級
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    /**
    * @brief 機器人軟件升級
    * @param [in] filePath 軟件升級包全路徑
    * @param [in] block 是否阻塞至升級完成 true:阻塞；false:非阻塞
    * @return  錯誤碼
    */
    int SoftwareUpgrade(string filePath, bool block);

獲取機器人軟件升級狀態
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    /**
    * @brief  獲取機器人軟件升級狀態
    * @param [out] state 機器人軟件包升級狀態  0-空閒中或上傳升級包中；1~100：升級完成百分比；-1:升級軟件失敗；-2：校驗失敗；-3：版本校驗失敗；-4：解壓失敗；-5：用戶配置升級失敗；-6：外設配置升級失敗；-7：擴展軸配置升級失敗；-8：機器人配置升級失敗；-9：DH參數配置升級失敗
    * @return  錯誤碼
    */
    int GetSoftwareUpgradeState(ref int state);

機器人軟件升級代碼示例
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    private void button48_Click(object sender, EventArgs e)
    {
        robot.SoftwareUpgrade("D://zUP/QNX382/software.tar.gz", false);
        while (true)
        {
            int curState = -1;
            robot.GetSoftwareUpgradeState(ref curState);
            Console.WriteLine("upgrade state is {0}", curState);
            Thread.Sleep(300);
        }
    }

下載點位表
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    /** 
    * @brief 點位表從機器人控制器下載到本地計算機 
    * @param [in] pointTableName 控制器中的點位表名稱：pointTable1.db
    * @param [in] saveFilePath 點位表下載到計算機的路徑 C://test/
    * @return 錯誤碼 
    */
    int PointTableDownLoad(string pointTableName, string saveFilePath);

上傳點位表
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    /** 
    * @brief 點位表從本地計算機上傳至機器人控制器 
    * @param [in] pointTableFilePath 點位表在本地計算機的絕對路徑C://test/pointTabl e1.db
    * @return 錯誤碼 
    */
    int PointTableUpLoad(string pointTableFilePath);

點位表更新Lua程序
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    /** 
    * @brief 使用給定的點位表更新lua程序中的點
    * @param [in] pointTableName 控制器中的點位表名稱："pointTable1.db", 當點位表爲空，即""時，表示將lua程序更新爲未應用點位表的初始程序
    * @param [in] luaFileName 要更新的lua文件名稱   "test.lua"
    * @param [out] errorStr 點位表更新lua錯誤信息  
    * @return 錯誤碼 
    */
    int PointTableUpdateLua(string pointTableName, string luaFileName, ref string errorStr);

切換點位表並應用
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    /** 
    * @brief 切換點位表並應用
    * @param [in] pointTableName 要切換的點位表名稱   "pointTable1.db"
    * @param [out] errorStr 切換點位表錯誤信息   
    * @return 錯誤碼 
    */
    int PointTableSwitch(string pointTableName, ref string errorStr);

機器人點位表操作代碼示例
++++++++++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    private void btnUpload_Click(object sender, EventArgs e)
    {
        string save_path = "D://zDOWN/";
        string point_table_name = "test_point_A.db";
        int rtn = robot.PointTableDownLoad(point_table_name, save_path);
        Console.WriteLine("download : {0} fail: {1}", point_table_name, rtn);

        string upload_path = "D://zUP/test_point_A.db";
        rtn = robot.PointTableUpLoad(upload_path);
        Console.WriteLine("retval is: {0}", rtn);

        string point_tablename = "test_point_A.db";
        string lua_name = "Text1.lua";

        string errorStr = "";
        rtn = robot.PointTableUpdateLua(point_tablename, lua_name, ref errorStr);
        Console.WriteLine("retval is: {0}", rtn);
    }

控制器日誌下載
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    /**
    * @brief  控制器日誌下載
    * @param [in] savePath 保存文件路徑"D://zDown/"
    * @return  錯誤碼
    */
    int RbLogDownload(string savePath);

所有數據源下載
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    /**
    * @brief 所有數據源下載
    * @param [in] savePath 保存文件路徑"D://zDown/"
    * @return  錯誤碼
    */
    int AllDataSourceDownload(string savePath);

數據備份包下載
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    /**
    * @brief 數據備份包下載
    * @param [in] savePath 保存文件路徑"D://zDown/"
    * @return  錯誤碼
    */
    int DataPackageDownload(string savePath);

下載控制器數據代碼示例
+++++++++++++++++++++++++++++
.. code-block:: c#
    :linenos:

    private void button50_Click(object sender, EventArgs e)
    {
        int rtn = robot.RbLogDownload("D://zDOWN/");
        Console.WriteLine("RbLogDownload rtn is {0}", rtn);

        rtn = robot.AllDataSourceDownload("D://zDOWN/");
        Console.WriteLine("AllDataSourceDownload rtn is {0}", rtn);

        rtn = robot.DataPackageDownload("D://zDOWN/");
        Console.WriteLine("DataPackageDownload rtn is {0}", rtn);
    }

機器人操作系統升級(LA控制箱)
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C#SDK-V1.1.8  Web-3.8.6

.. code-block:: c#
    :linenos:

    /**
     * @brief 機器人操作系統升級(LA控制箱)
     * @param [in] filePath 操作系統升級包全路徑
     * @return  錯誤碼
     */
    public int KernelUpgrade(string filePath)

獲取機器人操作系統升級結果(LA控制箱)
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C#SDK-V1.1.8  Web-3.8.6

.. code-block:: c#
    :linenos:

    /**
     * @brief 獲取機器人操作系統升級結果(LA控制箱)
     * @param [out] result 升級結果：0:成功；-1:失敗
     * @return  錯誤碼
     */
    public int GetKernelUpgradeResult(ref int[] result)

設置編碼器升級
++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C#SDK-V1.1.5  Web-3.8.4
    
.. code-block:: c#
    :linenos:

    /**
    * @brief 設置編碼器升級
    * @param [in] path 本地升級包全路徑(D://zUP/XXXXX.bin)
    * @return 錯誤碼
    */
    int SetEncoderUpgrade(string path);

設置關節固件升級
++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C#SDK-V1.1.5  Web-3.8.4
    
.. code-block:: c#
    :linenos:

    /**
    * @brief 設置關節固件升級
    * @param [in] type 升級文件類型；1-升級固件；2-升級從站配置文件
    * @param [in] path 本地升級包全路徑(D://zUP/XXXXX.bin)
    * @return 錯誤碼
    */
    int SetJointFirmwareUpgrade(int type, string path);

設置控制箱固件升級
++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C#SDK-V1.1.5  Web-3.8.4
    
.. code-block:: c#
    :linenos:

    /**
    * @brief 設置控制箱固件升級
    * @param [in] type 升級文件類型；1-升級固件；2-升級從站配置文件
    * @param [in] path 本地升級包全路徑(D://zUP/XXXXX.bin)
    * @return 錯誤碼
    */
    int SetCtrlFirmwareUpgrade(int type, string path);

設置末端固件升級
++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C#SDK-V1.1.5  Web-3.8.4
    
.. code-block:: c#
    :linenos:

    /**
    * @brief 設置末端固件升級
    * @param [in] type 升級文件類型；1-升級固件；2-升級從站配置文件
    * @param [in] path 本地升級包全路徑(D://zUP/XXXXX.bin)
    * @return 錯誤碼
    */
    int SetEndFirmwareUpgrade(int type, string path);

關節全參數配置文件升級
++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C#SDK-V1.1.5  Web-3.8.4
    
.. code-block:: c#
    :linenos:

    /**
    * @brief 關節全參數配置文件升級
    * @param [in] path 本地升級包全路徑(D://zUP/XXXXX.bin)
    * @return 錯誤碼
    */
    int JointAllParamUpgrade(string path);

機器人從站固件升級代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C#SDK-V1.1.5  Web-3.8.4
    
.. code-block:: c#
    :linenos:

    private void button83_Click(object sender, EventArgs e)
    {
        robot.RobotEnable(0);
        Thread.Sleep(200);
        int rtn = robot.JointAllParamUpgrade("D://zUP/upgrade/jointallparameters.db");
        Console.WriteLine($"robot JointAllParamUpgrade rtn is{rtn}");
        rtn = robot.SetCtrlFirmwareUpgrade(2, "D://zUP/upgrade/FAIR_Cobot_Cbd_Asix_V2.0.bin");
        Console.WriteLine($"robot SetCtrlFirmwareUpgrade rtn is{rtn}");
        rtn = robot.SetEndFirmwareUpgrade(2, "D://zUP/upgrade/FAIR_Cobot_Axle_Asix_V2.4.bin");
        Console.WriteLine($"robot SetEndFirmwareUpgrade rtn is {rtn}");
        robot.SetSysServoBootMode();
        rtn = robot.SetCtrlFirmwareUpgrade(1, "D://zUP/upgrade/FR_CTRL_PRIMCU_FV201212_MAIN_U4_T01_20250428(MT).bin");
        Console.WriteLine($"robot SetCtrlFirmwareUpgrade rtn is{rtn}");
        rtn = robot.SetEndFirmwareUpgrade(1, "D://zUP/upgrade/FR_END_FV201009_MAIN_U1_T01_20250428.bin");
        Console.WriteLine($"robot SetEndFirmwareUpgrade rtn is {rtn}");
        rtn = robot.SetJointFirmwareUpgrade(1, "D://zUP/upgrade/FR_SERVO_FV504214_MAIN_U7_T07_20250519.bin");
        Console.WriteLine($"robot SetJointFirmwareUpgrade rtn is{rtn}");
    }

機器人MCU日誌生成
++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: C#SDK-V1.1.9  Web-3.8.7
    
.. code-block:: c#
    :linenos:

    /**
    * @brief 機器人MCU日誌生成
    * @return 錯誤碼
    */
    public int RobotMCULogCollect();

設置端口通訊斷開時停止機器人運行
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c#
    :linenos:
    
    /**
    * @brief 設置端口通訊斷開時停止機器人運行
    * @param [in] portID 端口編號 0-8080；1-8083；2-20002；3-20004
    * @param [in] enable 0-關閉；1-開啟
    * @param [in] confirmTime 通訊中斷確認時長(ms)[0-5000]
    * @return  錯誤碼
    */
    public int SetRobotStopOnComDisc(int portID, bool enable, int confirmTime)

獲取端口通訊斷開時停止機器人運行參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c#
    :linenos:
    
    /**
    * @brief 獲取端口通訊斷開時停止機器人運行參數
    * @param [in] portID 端口編號 0-8080；1-8083；2-20002；3-20004
    * @param [out] enable 0-關閉；1-開啟
    * @param [out] confirmTime 通訊中斷確認時長(ms)[0-5000]
    * @return  錯誤碼
    */
    public int GetRobotStopOnComDisc(int portID, ref bool enable, ref int confirmTime)
    
端口通訊斷開時停止機器人運行參數代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    
.. code-block:: c#
    :linenos:
    
    void TestRobotStopOnComDisc()
    {
        int rtn = 0;

        // 設置四個端口的參數
        rtn = robot.SetRobotStopOnComDisc(0, true, 330);
        rtn = robot.SetRobotStopOnComDisc(1, true, 550);
        rtn = robot.SetRobotStopOnComDisc(2, true, 110);
        rtn = robot.SetRobotStopOnComDisc(3, true, 220);
        Console.WriteLine($"SetRobotStopOnComDisc {rtn}");

        bool enable = false;
        int confirmTime = 0;

        // 獲取並打印每個端口的設置
        robot.GetRobotStopOnComDisc(0, ref enable, ref confirmTime);
        Console.WriteLine($"GetRobotStopOnComDisc 8080 rtn {rtn}; enable is {(enable ? 1 : 0)}; confirm time is {confirmTime}");

        robot.GetRobotStopOnComDisc(1, ref enable, ref confirmTime);
        Console.WriteLine($"GetRobotStopOnComDisc 8083 rtn {rtn}; enable is {(enable ? 1 : 0)}; confirm time is {confirmTime}");

        robot.GetRobotStopOnComDisc(2, ref enable, ref confirmTime);
        Console.WriteLine($"GetRobotStopOnComDisc 20002 rtn {rtn}; enable is {(enable ? 1 : 0)}; confirm time is {confirmTime}");

        robot.GetRobotStopOnComDisc(3, ref enable, ref confirmTime);
        Console.WriteLine($"GetRobotStopOnComDisc 20004 rtn {rtn}; enable is {(enable ? 1 : 0)}; confirm time is {confirmTime}");

    }

UDP發送指令幀
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c#
    :linenos:

    /**
    * @brief UDP發送指令幀
    * @param [in] 指令幀
    * @return 錯誤碼
    */
    public int SendUDPFrame(string frame)
        
基於UDP通訊的SDK代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c#
    :linenos:

    void TestRobotUDP()
    {
        robot.OnUdpFrameReceived += (comType, frameCount, frameCmdID, contentLen, content) =>
        {
            Console.WriteLine($"[UDP響應] comType={comType}, count={frameCount}, cmdID={frameCmdID}, content={content}");
        };


        //發送幀
        string frameToSend = "/f/bIII52III236III7IIIMode(1)III/b/f";
        robot.SendUDPFrame(frameToSend);
        Thread.Sleep(2000);
        frameToSend = "/f/bIII52III236III7IIIMode(0)III/b/f";
        robot.SendUDPFrame(frameToSend);
        Thread.Sleep(2000);
        frameToSend = "/f/bIII41III201III153IIIMoveJ(53.857,-89.441,119.453,-22.664,61.059,3.369,-54.249,-491.930,375.396,96.474,-6.896,-7.783,0,0,100,100,100,0.000,0.000,0.000,0.000,-1,0,0,0,0,0,0,0)III/b/f";
        robot.SendUDPFrame(frameToSend);
        Thread.Sleep(2000);
        frameToSend = "/f/bIII42III203III163IIIMoveL(81.736,-85.284,114.974,-23.261,88.746,6.799,125.744,-506.570,375.396,96.474,-6.896,-7.783,0,0,100,100,100,-1,0,0.000,0.000,0.000,0.000,0,0,0,0,0,0,0,0,100,0)III/b/f";
        robot.SendUDPFrame(frameToSend);
        Thread.Sleep(2000);
        frameToSend = "/f/bIII47III400III15IIIGetMCVersion(1)III/b/f/f/bIII48III424III21IIIGetSlaveFirmVersion()III/b/f";
        robot.SendUDPFrame(frameToSend);
        Thread.Sleep(2000);

    }
        
設置用戶自定義機器人末端燈色
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c#
    :linenos:

    /**
    * @brief 設置用戶自定義機器人末端燈色
    * @param [in] r 末端紅燈控制；0-滅；1-亮
    * @param [in] g 末端綠燈控制；0-滅；1-亮
    * @param [in] b 末端藍燈控制；0-滅；1-亮
    * @return 錯誤碼
    */
    public int SetUserLEDColor(bool r, bool g, bool b)
            
設置用戶自定義機器人末端燈色的SDK代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c#
    :linenos:

    public void testled()
    {
        robot.SetUserLEDColor(true, true, true);
        robot.Sleep(1000);
        robot.SetUserLEDColor(false, false, false);
        robot.Sleep(1000);
        robot.SetUserLEDColor(true, false, false);
        robot.Sleep(1000);
        robot.SetUserLEDColor(false, true, false);
        robot.Sleep(1000);
        robot.SetUserLEDColor(false, false, true);
    }

透過 TCP 8080 發送自訂指令幀
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c#
    :linenos:

    /**
    * @brief 透過 TCP 8080 發送自訂指令幀（mTLS 模式下自動經加密通道）
    * @param frame 完整指令幀，如 "/f/bIII52III236III7IIIMode(0)III/b/f"
    * @return 錯誤碼
    */
    public int SendTCPFrame(string frame)

透過TCP 8080 發送自訂指令幀程式碼範例    
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c#
    :linenos:

    public void TestServoJTcp()
    {
        Func<double[], string> fmtArr = a =>
        {
            string[] s = new string[a.Length];
            for (int i = 0; i < a.Length; i++)
                s[i] = a[i].ToString("F3");
            return string.Join(",", s);
        };

        int tcpRcvCnt = 0;
        robot.OnTcpFrameReceived += frame =>
        {
            tcpRcvCnt++;
            Console.WriteLine($"[TCP rpy #{tcpRcvCnt}] {DateTime.Now:HH:mm:ss.fff} {frame}");
        };

        ROBOT_STATE_PKG pkg = new ROBOT_STATE_PKG();

        float vel = 0.0f;
        float acc = 0.0f;
        float cmdT = 0.008f;
        float filterT = 0.0f;
        float gain = 0.0f;
        byte flag = 0;
        int count = 500;
        float dt = 0.1f;
        int cmdID = 0;
        int frameCount = 0;   

        while (true)
        {
            JointPos j = new JointPos(0, -90, 90, 0, 0, 0);
            ExaxisPos epos = new ExaxisPos(0, 0, 0, 0);
            DescPose offset_pos = new DescPose(0, -90, 90, 0, 0, 0);
            robot.MoveJ(j, 0, 0, 100, 100, 100, epos, -1, 0, offset_pos);
            int ret = robot.GetActualJointPosDegree(flag, ref j);
            if (ret == 0)
            {
                count = 500;
                cmdID += 1;

                {
                    string s = "ServoMoveStart()";
                    FRAME f = new FRAME
                    {
                        count = frameCount++,
                        cmdID = 689,
                        content = s,
                        contentLen = s.Length,
                        head = "/f/b",
                        tail = "/b/f"
                    };
                    robot.SendTCPFrame(FrameHandle.PackFrame(f));
                }

                while (count > 0)
                {
                    {
                        string jointStr = fmtArr(j.jPos);
                        string axisStr = fmtArr(epos.ePos);
                        string s = $"ServoJ({jointStr},{axisStr},{acc:F3},{vel:F3},{cmdT:F3},{filterT:F3},{gain:F3},{cmdID})";
                        FRAME f = new FRAME
                        {
                            count = frameCount++,
                            cmdID = 376,
                            content = s,
                            contentLen = s.Length,
                            head = "/f/b",
                            tail = "/b/f"
                        };
                        robot.SendTCPFrame(FrameHandle.PackFrame(f));
                    }

                    j.jPos[0] += dt;
                    j.jPos[3] += dt;
                    j.jPos[4] += dt;
                    j.jPos[5] += dt;
                    epos.ePos[0] += dt;
                    count -= 1;
                    Thread.Sleep(1);
                    robot.GetRobotRealTimeState(ref pkg);
                    Console.WriteLine($"Servoj命令數量: {pkg.servoJCmdNum}");
                    Console.WriteLine($"Servoj Count {pkg.servoJCmdNum}; last pos is {pkg.lastServoTarget[0]} {pkg.lastServoTarget[1]} {pkg.lastServoTarget[2]} {pkg.lastServoTarget[3]} {pkg.lastServoTarget[4]} {pkg.lastServoTarget[5]}");
                }

                {
                    string s = "ServoMoveEnd()";
                    FRAME f = new FRAME
                    {
                        count = frameCount++,
                        cmdID = 690,
                        content = s,
                        contentLen = s.Length,
                        head = "/f/b",
                        tail = "/b/f"
                    };
                    robot.SendTCPFrame(FrameHandle.PackFrame(f));
                }

                Thread.Sleep(1000);
            }
        }
    }    

資料備份包上傳升級  
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c#
    :linenos:

    /**
    * @brief 資料備份包上傳升級
    * @param [in] filePath 上傳資料備份包檔案路徑；D://zUP/fr_user_data.tar.gz
    * @return 錯誤碼
    */
    public int DataPackageUpgrade(string filePath)
    
取得資料備份包升級進度百分比  
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c#
    :linenos:

    /**
    * @brief 取得資料備份包升級進度百分比
    * @param [out] progress 升級進度百分比[0-100], -1:升級失敗
    * @return 錯誤碼
    */
    public int GetDataPackageUpgradeProgress(ref int progress)
    
取得關節全參數升級進度百分比  
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c#
    :linenos:

    /**
    * @brief 取得關節全參數升級進度百分比
    * @param [out] progress 升級進度百分比[0-100], -1:升級失敗
    * @return 錯誤碼
    */
    public int GetJointAllParamUpgradeProgress(ref int progress)
        
資料備份包上傳升級並查詢升級進度程式碼範例  
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c#
    :linenos:

    public void TestDataPackageUpgrade()
    {
        int rtn = robot.DataPackageUpgrade("D://zUP/upgrade/FR5/fr_user_data.tar.gz");
        Console.WriteLine($"robot DataPackageUpgrade rtn is {rtn}");

        int upgradeProgress = 0;
        while (upgradeProgress < 100)
        {
            int ret = robot.GetDataPackageUpgradeProgress(ref upgradeProgress);
            Console.WriteLine($"robot data package upgrade progress : {upgradeProgress}, rtn : {ret}");
            if (ret != 0 || upgradeProgress == -1)
            {
                break;
            }
            Thread.Sleep(200);
        }
    }
            
關節全參數升級並查詢關節全參數升級進度程式碼範例  
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c#
    :linenos:
    
    public void TestJointAllParamUpgrade()
    {
        robot.RobotEnable(0);
        Thread.Sleep(200);
        int rtn = robot.JointAllParamUpgrade("D://zUP/upgrade/FR5/jointallparameters.db");
        Console.WriteLine($"robot JointAllParamUpgrade rtn is {rtn}");

        int upgradeProgress = 0;
        while (upgradeProgress < 100)
        {
            int ret = robot.GetJointAllParamUpgradeProgress(ref upgradeProgress);
            Console.WriteLine($"robot joint all param upgrade progress : {upgradeProgress}, rtn : {ret}");
            if (ret != 0 || upgradeProgress == -1)
            {
                break;
            }
            Thread.Sleep(200);
        }
    }    

摇枪摆动参数设置代码示例  
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

.. code-block:: c#
    :linenos:

    public void TestWeaveSetParaWithParam()
    {
        int rtn;

        // 舊調用方式（不傳搖槍參數，默認0），驗證參數兼容
        //rtn = robot.WeaveSetPara(0, 0, 2.0, 0, 10.0, 0.0, 0.0, 0, 0, 0, 0, 0, 60.0);
        //Console.WriteLine($"WeaveSetPara(14 params) rtn is {rtn}");

        // 新調用方式：擺動類型10(搖槍擺動) + 擺長20mm、擺角15°
        rtn = robot.WeaveSetPara(0, 10, 1.0, 0, 2.0, 0.0, 0.0, 0, 50, 80, 0, 1, 0.0, 0.0, 20.0, 15.0);
        Console.WriteLine($"WeaveSetPara(16 params) rtn is {rtn}");

        JointPos j1 = new JointPos(-72.561f, -38.933f, 92.047f, -143.101f, -90.000f, 17.439f);
        JointPos j2 = new JointPos(-100.211f, -44.358f, 105.565f, -151.192f, -90.007f, -10.211f);

        DescPose desc_pos1 = new DescPose(-300.008f, 599.999f, -199.999f, -0.013f, -0.004f, 0.000f);
        DescPose desc_pos2 = new DescPose(-0.004f, 599.977f, -200.038f, -0.017f, -0.004f, 0.000f);

        DescPose offset_pos = new DescPose(0, 0, 0, 0, 0, 0);
        ExaxisPos epos = new ExaxisPos(0, 0, 0, 0);
        int tool = 1;
        int user = 0;
        float vel = 100.0f;
        float acc = 100.0f;
        float ovl = 100.0f;
        float oacc = 100.0f;
        float blendT = -1.0f;
        float blendR = -1.0f;
        byte flag = 0;
        byte search = 0;
        int blendMode = 0;
        int velAccMode = 0;
        robot.SetSpeed(5);

        rtn = robot.MoveJ(j1, desc_pos1, tool, user, vel, acc, ovl, epos, blendT, flag, offset_pos);
        Console.WriteLine($"movej errcode:{rtn}");

        rtn = robot.WeaveStart(0);
        Console.WriteLine($"WeaveStart rtn is {rtn}");

        rtn = robot.MoveL(j2, desc_pos2, tool, user, vel, acc, ovl, blendR, blendMode, epos, search, flag, offset_pos, oacc, velAccMode, 0, 10);
        Console.WriteLine($"movel errcode:{rtn}");

        rtn = robot.WeaveEnd(0);
        Console.WriteLine($"WeaveEnd rtn is {rtn}");
    }    