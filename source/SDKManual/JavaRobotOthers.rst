其他接口
================

.. toctree:: 
    :maxdepth: 5

獲取SSH公鑰
+++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 獲取SSH公鑰
    * @param [out] keygen 公鑰
    * @return 錯誤碼
    */
    int GetSSHKeygen(String[] keygen)

下發SCP指令
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.6-3.8.3

.. code-block:: Java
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
    int SetSSHScpCmd(int mode, String sshname, String sship, String usr_file_url, String robot_file_url)

計算指定路徑下文件的MD5值
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 計算指定路徑下文件的MD5值
    * @param [in] file_path 文件路徑包含文件名，默認Traj文件夾路徑爲:"/fruser/traj/",如"/fruser/traj/trajHelix_aima_1.txt"
    * @param [out] md5 文件MD5值
    * @return 錯誤碼
    */
    int ComputeFileMD5(String file_path, String[] md5)

機器人SSH、MD5指令代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestSSHMd5(Robot robot)
    {
        String file_path= "/fruser/airlab.lua";
        String[] md5 =new String[]{""};

        String[] ssh_keygen=new String[]{""};
        int retval = robot.GetSSHKeygen(ssh_keygen);
        System.out.println(ssh_keygen[0]);

        String ssh_name = "fr";
        String ssh_ip = "192.168.58.45";
        String ssh_route = "/home/fr";
        String ssh_robot_url = "/root/robot/dhpara.config";
        retval = robot.SetSSHScpCmd(1, ssh_name, ssh_ip, ssh_route, ssh_robot_url);
        System.out.println("SetSSHScpCmd retval is:"+ retval);
        System.out.println("robot url is:"+ ssh_robot_url);

        robot.ComputeFileMD5(file_path, md5);
        System.out.println("md5 is:+"+ md5[0]);
        return 0;
    }

設置機器人 20004 端口反饋週期
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 設置機器人 20004 端口反饋週期
    * @param [in] period 機器人 20004 端口反饋週期(ms)
    * @return  錯誤碼
    */
    public int SetRobotRealtimeStateSamplePeriod(int period)

獲取機器人 20004 端口反饋週期
++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  獲取機器人 20004 端口反饋週期
    * @return  List[0]:錯誤碼; List[1]:機器人 20004 端口反饋週期(ms)
    */
    public List<Integer> GetRobotRealtimeStateSamplePeriod()

機器人20004端口狀態反饋週期配置代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestRealtimePeriod(Robot robot)
    {
        robot.SetRobotRealtimeStateSamplePeriod(10);
        List<Integer> getPeriod = new ArrayList<>();
        getPeriod=robot.GetRobotRealtimeStateSamplePeriod();
        robot.Sleep(1000);

        return 0;
    }

機器人軟件升級
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
     * @brief 機器人軟件升級
     * @param [in] filePath 軟件升級包全路徑
     * @param [in] block 是否阻塞至升級完成 true:阻塞；false:非阻塞
     * @return  錯誤碼
     */
    public int SoftwareUpgrade(String filePath, boolean block)

獲取機器人軟件升級狀態
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief  獲取機器人軟件升級狀態
    * @return  List[0]:錯誤碼; List[1]:機器人軟件升級狀態 0-空閒中或上傳升級包中；1~100：升級完成百分比；-1:升級軟件失敗；-2：校驗失敗；-3：版本校驗失敗；-4：解壓失敗；-5：用戶配置升級失敗；-6：外設配置升級失敗；-7：擴展軸配置升級失敗；-8：機器人配置升級失敗；-9：DH參數配置升級失敗
    */
    public List<Integer> GetSoftwareUpgradeState()

機器人軟件升級代碼示例
+++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestUpgrade(Robot robot)
    {
        robot.SoftwareUpgrade("D://zUP/QNX382/software.tar.gz", false);
        while (true)
        {
            List<Integer> inter=new ArrayList<>();
            inter=robot.GetSoftwareUpgradeState();
            System.out.println("upgrade state is:"+ inter.get(1));
            robot.Sleep(300);
        }
    }

下載點位表數據庫
+++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 下載點位表數據庫 
    * @param [in] pointTableName 要下載的點位表名稱    pointTable1.db
    * @param [in] saveFilePath 下載點位表的存儲路徑   C://test/
    * @return 錯誤碼 
    */
    int PointTableDownLoad(String pointTableName, String saveFilePath);

上傳點位表數據庫
+++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 上傳點位表數據庫 
    * @param [in] pointTableFilePath 上傳點位表的全路徑名   C://test/pointTable1.db
    * @return 錯誤碼 
    */
    int PointTableUpLoad(String pointTableFilePath);

點位表更新lua文件
+++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /** 
    * @brief 點位表更新lua文件
    * @param [in] pointTableName 要切換的點位表名稱   "pointTable1.db",當點位表爲空，即""時，表示將lua程序更新爲未應用點位表的初始程序
    * @param [in] luaFileName 要更新的lua文件名稱   "testPointTable.lua"
    * @param [out] errorStr 切換點位表錯誤信息
    * @return 錯誤碼 
    */
    int PointTableUpdateLua(String pointTableName, String luaFileName, String errorStr);

機器人點位表操作代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestPointTable(Robot robot)
    {
        String save_path = "D://zDOWN/";
        String point_table_name = "point_table_FR5.db";
        int rtn = robot.PointTableDownLoad(point_table_name, save_path);

        String upload_path = "D://zUP/point_table_FR5.db";
        rtn = robot.PointTableUpLoad(upload_path);

        String point_tablename = "point_table_FR5.db";
        String lua_name = "airlab.lua";
        String err="";
        rtn = robot.PointTableUpdateLua(point_tablename, lua_name,err);

        robot.CloseRPC();
        return 0;
    }

控制器日誌下載
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.4-3.8.1

.. code-block:: Java
    :linenos:

    /** 
    * @brief 控制器日誌下載
    * @param [in] savePath 保存文件路徑"D://zDown/"
    * @return 錯誤碼
    */
    int RbLogDownload(String savePath);

所有數據源下載
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.4-3.8.1

.. code-block:: Java
    :linenos:

    /** 
    * @brief 所有數據源下載
    * @param [in] savePath 保存文件路徑"D://zDown/"
    * @return 錯誤碼
    */
    int AllDataSourceDownload(String savePath);

數據備份包下載
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.4-3.8.1

.. code-block:: Java
    :linenos:

    /** 
    * @brief 數據備份包下載
    * @param [in] savePath 保存文件路徑"D://zDown/"
    * @return 錯誤碼
    */
    int DataPackageDownload(String savePath);

下載控制器數據代碼示例
+++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestDownLoadRobotData(Robot robot)
    {
        int rtn = robot.RbLogDownload("D://zDOWN/");

        rtn = robot.AllDataSourceDownload("D://zDOWN/");

        rtn = robot.DataPackageDownload("D://zDOWN/");
        return 0;
    }

設置編碼器升級
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.7-3.8.4

.. code-block:: Java
    :linenos:

    /**
    * @brief 設置編碼器升級
    * @param [in] path 本地升級包全路徑(D://zUP/XXXXX.bin)
    * @return 錯誤碼
    */
    int SetEncoderUpgrade(String path)

設置關節固件升級
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.7-3.8.4

.. code-block:: Java
    :linenos:

    /**
    * @brief 設置關節固件升級
    * @param [in] type 升級文件類型；1-升級固件；2-升級從站配置文件
    * @param [in] path 本地升級包全路徑(D://zUP/XXXXX.bin)
    * @return 錯誤碼
    */
    public int SetJointFirmwareUpgrade(int type, String path)

設置控制箱固件升級
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.7-3.8.4

.. code-block:: Java
    :linenos:

    /**
    * @brief 設置控制箱固件升級
    * @param [in] type 升級文件類型；1-升級固件；2-升級從站配置文件
    * @param [in] path 本地升級包全路徑(D://zUP/XXXXX.bin)
    * @return 錯誤碼
    */
    public int SetCtrlFirmwareUpgrade(int type, String path)

設置末端固件升級
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.7-3.8.4

.. code-block:: Java
    :linenos:

    /**
    * @brief 設置末端固件升級
    * @param [in] type 升級文件類型；1-升級固件；2-升級從站配置文件
    * @param [in] path 本地升級包全路徑(D://zUP/XXXXX.bin)
    * @return 錯誤碼
    */
    public int SetEndFirmwareUpgrade(int type, String path)

關節全參數配置文件升級
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.7-3.8.4

.. code-block:: Java
    :linenos:

    /**
    * @brief 關節全參數配置文件升級
    * @param [in] path 本地升級包全路徑(D://zUP/XXXXX.bin)
    * @return 錯誤碼
    */
    public int JointAllParamUpgrade(String path)

取得關節全參數升級進度百分比
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 取得關節全參數升級進度百分比
    * @return List[0]:錯誤碼; List[1]:升級進度百分比[0-100], -1:升級失敗
    */
    public List<Integer> GetJointAllParamUpgradeProgress()

關節全參數升級並查詢關節全參數升級進度程式碼範例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void TestJointAllParamUpgrade(Robot robot)
    {
        ROBOT_STATE_PKG pkg = new ROBOT_STATE_PKG();
        int rtn = 0;

        robot.RobotEnable(0);
        robot.Sleep(200);

        rtn = robot.JointAllParamUpgrade("D://zUP/upgrade/FR3WMS/jointallparameters.db");
        System.out.println("robot JointAllParamUpgrade rtn is " + rtn);
        int upgradeProgress = 0;
        while (upgradeProgress < 100)
        {
            List<Integer> state = robot.GetJointAllParamUpgradeProgress();
            upgradeProgress = state.get(1);
            System.out.println("robot joint all param upgrade progress : " + upgradeProgress);
            robot.Sleep(200);
        }
    }    

機器人從站固件升級代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void TestFirmWareUpgrade(Robot robot)
    {
        robot.RobotEnable(0);
        robot.Sleep(200);
        int rtn = robot.JointAllParamUpgrade("D://zUP/standardQX/jointallparametersFR56.0.db");
        System.out.println("robot JointAllParamUpgrade rtn is:"+ rtn);

        rtn = robot.SetCtrlFirmwareUpgrade(2, "D://zUP/upgrade/FAIR_Cobot_Cbd_Asix_V2.0.bin");
        System.out.println("robot SetCtrlFirmwareUpgrade config param rtn is:"+ rtn);

        rtn = robot.SetEndFirmwareUpgrade(2, "D://zUP/upgrade/FAIR_Cobot_Axle_Asix_V2.4.bin");
        System.out.println("robot SetEndFirmwareUpgrade config param rtn is:"+ rtn);

        robot.SetSysServoBootMode();
        rtn = robot.SetCtrlFirmwareUpgrade(1, "D://zUP/standardQX/FR_CTRL_PRIMCU_FV201010_MAIN_U4_T01_20240529.bin");
        System.out.println("robot SetCtrlFirmwareUpgrade rtn is:"+ rtn);

        rtn = robot.SetEndFirmwareUpgrade(1, "D://zUP/standardQX/FR_END_FV201010_MAIN_U01_T01_20250522.bin");
        System.out.println("robot SetEndFirmwareUpgrade rtn is:"+ rtn);

        rtn = robot.SetJointFirmwareUpgrade(1, "D://zUP/standardQX/FR_SERVO_FV502211_MAIN_U7_T07_20250217.bin");
        System.out.println("robot SetJointFirmwareUpgrade rtn is:"+ rtn);

        robot.CloseRPC();
    }

機器人操作系統升級(LA控制箱)
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 機器人操作系統升級(LA控制箱)
     * @param [in] filePath 操作系統升級包全路徑
     * @return  錯誤碼
     */
    public int KernelUpgrade(String filePath)

獲取機器人操作系統升級結果(LA控制箱)
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. versionadded:: Java SDK-v1.0.9-3.8.6

.. code-block:: Java
    :linenos:

    /**
     * @brief 獲取機器人操作系統升級結果(LA控制箱)
     * @param [out] result 升級結果：0:成功；-1:失敗
     * @return  錯誤碼
     */
    public int GetKernelUpgradeResult(int[] result)

機器人MCU日誌生成
+++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 機器人MCU日誌生成
    * @return 錯誤碼
    */
    public int RobotMCULogCollect()

設置端口通訊斷開時停止機器人運行
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 設置端口通訊斷開時停止機器人運行
    * @param portID 端口編號 0-8080；1-8083；2-20002；3-20004
    * @param enable 0-關閉；1-開啟
    * @param confirmTime 通訊中斷確認時長(ms)[0-5000]
    * @return 錯誤碼
    */
    public int SetRobotStopOnComDisc(int portID, bool enable, int confirmTime)
    
獲取端口通訊斷開時停止機器人運行參數
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 獲取端口通訊斷開時停止機器人運行參數
    * @param portID 端口編號 0-8080；1-8083；2-20002；3-20004
    * @param enable 結果陣列，index 0: 0-關閉；1-開啟
    * @param confirmTime 結果陣列，index 0: 通訊中斷確認時長(ms)[0-5000]
    * @return 錯誤碼
    */
    public int GetRobotStopOnComDisc(int portID, int[] enable, int[] confirmTime)

端口通訊斷開時停止機器人運行參數代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    void TestRobotStopOnComDisc(Robot robot)
    {
        int[] enable = {0};
        int[] confirmTime = {0};
        int rtn = 0;
        rtn = robot.SetRobotStopOnComDisc(0, true, 330);
        rtn = robot.SetRobotStopOnComDisc(1, true, 550);
        rtn = robot.SetRobotStopOnComDisc(2, true, 110);
        rtn = robot.SetRobotStopOnComDisc(3, true, 220);
        System.out.printf("SetRobotStopOnComDisc %d\n", rtn);

        robot.GetRobotStopOnComDisc(0, enable, confirmTime);
        System.out.printf("GetRobotStopOnComDisc 8080 rtn %d; enable is %d; confirm time is %d\n", rtn, enable[0], confirmTime[0]);
        robot.GetRobotStopOnComDisc(1, enable, confirmTime);
        System.out.printf("GetRobotStopOnComDisc 8083 rtn %d; enable is %d; confirm time is %d\n", rtn, enable[0], confirmTime[0]);
        robot.GetRobotStopOnComDisc(2, enable, confirmTime);
        System.out.printf("GetRobotStopOnComDisc 20002 rtn %d; enable is %d; confirm time is %d\n", rtn, enable[0], confirmTime[0]);
        robot.GetRobotStopOnComDisc(3, enable, confirmTime);
        System.out.printf("GetRobotStopOnComDisc 20004 rtn %d; enable is %d; confirm time is %d\n", rtn, enable[0], confirmTime[0]);

        return;
    }

UDP發送指令幀
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief UDP發送指令幀
    * @param frame 指令幀
    * @return 錯誤碼
    */
    public int SendUDPFrame(String frame)
    
關於UDP通訊的SDK代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void TestRobotUDP (Robot robot) {
        robot.udpCmdClient.SetUDPCmdRpyCallback((srcType, count, cmdID, dataLen, content) -> {
            System.out.println("\n[收到機器人 UDP 回覆]");
            System.out.println("srcType: " + srcType);
            System.out.println("count: " + count);
            System.out.println("cmdID: " + cmdID);
            System.out.println("dataLen: " + dataLen);
            System.out.println("內容 (content): " + content);
            return 0;
        });
        // 發送幀
        String frameToSend = "/f/bIII52III236III7IIIMode(1)III/b/f";
        robot.SendUDPFrame(frameToSend);
        robot.Sleep(2000);
        frameToSend = "/f/bIII52III236III7IIIMode(0)III/b/f";
        robot.SendUDPFrame(frameToSend);
        robot.Sleep(2000);
        frameToSend = "/f/bIII41III201III153IIIMoveJ(53.857,-89.441,119.453,-22.664,61.059,3.369,-54.249,-491.930,375.396,96.474,-6.896,-7.783,0,0,100,100,100,0.000,0.000,0.000,0.000,-1,0,0,0,0,0,0,0)III/b/f";
        robot.SendUDPFrame(frameToSend);
        robot.Sleep(2000);
        frameToSend = "/f/bIII42III203III163IIIMoveL(81.736,-85.284,114.974,-23.261,88.746,6.799,125.744,-506.570,375.396,96.474,-6.896,-7.783,0,0,100,100,100,-1,0,0.000,0.000,0.000,0.000,0,0,0,0,0,0,0,0,100,0)III/b/f";
        robot.SendUDPFrame(frameToSend);
        robot.Sleep(2000);
        frameToSend = "/f/bIII47III400III15IIIGetMCVersion(1)III/b/f/f/bIII48III424III21IIIGetSlaveFirmVersion()III/b/f";
        robot.SendUDPFrame(frameToSend);
        robot.Sleep(2000);
    }
        
設置用戶自定義機器人末端燈色
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 設置用戶自定義機器人末端燈色
    * @param r 末端紅燈控制；0-滅；1-亮
    * @param g 末端綠燈控制；0-滅；1-亮
    * @param b 末端藍燈控制；0-滅；1-亮
    * @return 錯誤碼
    */
    public int SetUserLEDColor(bool r, bool g, bool b)
            
設置用戶自定義機器人末端燈色的SDK代碼示例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public void testled(robot)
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

透過TCP8080發送自訂指令幀
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 透過 TCP 8080 發送自訂指令幀（mTLS 模式下自動經加密通道）
    * @param frame 完整指令幀，如 "/f/bIII52III236III7IIIMode(0)III/b/f"
    * @return 錯誤碼
    */
    public int SendTCPFrame(String frame)
                    
透過TCP8080發送自訂指令幀程式碼範例
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 僅 TCP 8080 通道驗證
    */
    public static void TestSendModeTcp(Robot robot)
    {
        String program_name = "mtls.lua";
        String[] loaded_name = {""};
        int[] state = {0};
        int[] line = {0};

        System.out.println("========== Mode 指令 TCP 8080 通道驗證 ==========");
        System.out.println(robot.IsEncryptEnabled() ? "[狀態] mTLS 已啟用" : "[狀態] 明文模式（對照）");

        robot.SetTcpFrameListener(frame ->
                System.out.println("[TCP 應答] " + frame));

        String mode0 = "/f/bIII52III236III7IIIMode(0)III/b/f";
        String mode1 = "/f/bIII52III236III7IIIMode(1)III/b/f";

        System.out.println("[發送] " + mode0);
        robot.SendTCPFrame(mode0);
        robot.Sleep(1000);
        System.out.println("[發送] " + mode1);
        robot.SendTCPFrame(mode1);
        robot.Sleep(1000);
        System.out.println("[發送] " + mode0);
        robot.SendTCPFrame(mode0);

        robot.Mode(0);
        robot.LoadDefaultProgConfig(0, program_name);
        robot.ProgramLoad(program_name);

        robot.SetSpeedInstant(50);

        robot.ProgramRun();
        robot.Sleep(5000);
        robot.PauseMotion();
        robot.GetProgramState(state);
        System.out.println("program state:" + state[0]);
        java.util.List<Integer> lineRtn = robot.GetCurrentLine();
        System.out.println("current line:" + lineRtn.get(1));
        robot.GetLoadedProgram(loaded_name);
        System.out.println("program name:" + loaded_name[0]);

        robot.ResumeMotion();
        robot.Sleep(2000);
        robot.PauseMotion();
        robot.Sleep(2000);

        System.out.println("========== TCP 驗證結束（應答見上方列印） ==========");
    }    

數據備份包上傳升級
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 數據備份包上傳升級
    * @param filePath 上傳數據備份包文件路徑；D://zUP/fr_user_data.tar.gz
    * @param isSafetyParamUpgrade 是否升級安全配置參數
    * @param pwd 安全密碼
    * @return 錯誤碼
    */
    public int DataPackageUpgrade(String filePath, boolean isSafetyParamUpgrade, String pwd)

取得資料備份包升級進度百分比
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    /**
    * @brief 取得資料備份包升級進度百分比
    * @return List[0]:錯誤碼; List[1]:升級進度百分比[0-100], -1:升級失敗
    */
    public List<Integer> GetDataPackageUpgradeProgress()

資料備份包上傳升級並查詢升級進度程式碼範例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static void TestDataPackageUpgrade(Robot robot)
    {
        ROBOT_STATE_PKG pkg = new ROBOT_STATE_PKG();
        int rtn = 0;
        robot.Sleep(200);

        rtn = robot.DataPackageUpgrade("D://zUP/upgrade/FR3WMS/fr_user_data.tar.gz", true, "12345678");
        System.out.println("robot DataPackageUpgrade rtn is " + rtn);

        int upgradeProgress = 0;
        while (upgradeProgress < 100)
        {
            List<Integer> state = robot.GetDataPackageUpgradeProgress();
            upgradeProgress = state.get(1);
            System.out.println("robot data package upgrade progress : " + upgradeProgress);
            robot.Sleep(200);
        }

    }

搖槍擺動參數設置代碼示例
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.. code-block:: Java
    :linenos:

    public static int TestWeaveWithSwing(Robot robot)
    {
        int rtn = 0;
        JointPos j1 = new JointPos(-72.561, -38.933, 92.047, -143.101, -90.000, 17.439);
        JointPos j2 = new JointPos(-100.211, -44.358, 105.565, -151.192, -90.007, -10.211);

        DescPose desc_pos1 = new DescPose(-300.008, 599.999, -199.999, -0.013, -0.004, 0.000);
        DescPose desc_pos2 = new DescPose(-0.004, 599.977, -200.038, -0.017, -0.004, 0.000);

        DescPose offset_pos = new DescPose(0, 0, 0, 0, 0, 0);
        ExaxisPos epos = new ExaxisPos(0, 0, 0, 0);
        int tool = 1;
        int user = 0;
        double vel = 100.0;
        double acc = 100.0;
        double ovl = 100.0;
        double oacc = 100.0;
        double blendT = -1.0;
        double blendR = -1.0;
        int flag = 0;
        int search = 0;
        int blendMode = 0;
        int velAccMode = 0;
        robot.SetSpeed(5);

        rtn = robot.WeaveSetPara(0, 10, 1.000000, 0, 2.000000, 0.000000, 0.000000, 0, 50, 80, 0, 1, 0.000000, 0.000000, 20, 15);
        System.out.println("rtn is: " + rtn);
        rtn = robot.MoveJ(j1, desc_pos1, tool, user, vel, acc, ovl, epos, blendT, flag, offset_pos);
        System.out.printf("movej errcode:%d\n", rtn);
        robot.WeaveStart(0);
        rtn = robot.MoveL(j2, desc_pos2, tool, user, vel, acc, ovl, blendR, blendMode, epos, search, flag, offset_pos, oacc, velAccMode, 0, 10);
        System.out.printf("movel errcode:%d\n", rtn);
        robot.WeaveEnd(0);

        robot.Sleep(1000);
        robot.CloseRPC();
        robot.Sleep(1000);
        return 0;
    }    