好了，根據我們原先訂定開發螺絲機的目標，這份專案內有很多東西不是我們會用到的。一樣，我會給你它的GUI和Digital I/O，請你幫我移除所有我們部會用到的DIO:

```
// GUI layout
namespace BU18Screw
{
    partial class ScrewForm
    {
        private System.ComponentModel.IContainer components = null;
        protected override void Dispose(bool disposing)
        {
            if (disposing && (components != null))
            {
                components.Dispose();
            }
            base.Dispose(disposing);
        }

        #region Windows Form 設計工具產生的程式碼

        private void InitializeComponent()
        {
            this.robotPage = new System.Windows.Forms.TabPage();
            this.robotPosTuner = new RobotUiLibrary.RobotPositionTunerUI();
            this.robotUiControl_EpsonRobot = new RobotUiLibrary.RobotUiControl();
            this.cameraAndImgProcPage = new System.Windows.Forms.TabPage();
            this.mtdViewButton1 = new MtdLibrary.DisplayControl.Base.MtdViewButton();
            this.lblVisionReceipe = new MtdLibrary.DisplayControl.Base.MtdViewLabel();
            this.cmbVisionReceipe = new MtdLibrary.DisplayControl.Base.MtdViewComboBox();
            this.tcCCDDisplaySelect = new MtdLibrary.DisplayControl.Base.MtdViewTabControl();
            this.alignmentPage = new System.Windows.Forms.TabPage();
            this.eyeInHandUI = new MtdVisionAlignment.EyeInHandUI();
            this.barcodePage = new System.Windows.Forms.TabPage();
            this.stepTestPage = new System.Windows.Forms.TabPage();
            this.panelTest = new System.Windows.Forms.Panel();
            this.grpBoxScrewPosCal = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.threadSRUI_ScrewPosCal = new AutoProcess.ThreadStepRunUI();
            this.grpBoxScrewSignal = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.threadSRUI_ScrewSignal = new AutoProcess.ThreadStepRunUI();
            this.grpBoxScrewResult = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.threadSRUI_ScrewResult = new AutoProcess.ThreadStepRunUI();
            this.grpBoxScrewProc = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.threadSRUI_Screw = new AutoProcess.ThreadStepRunUI();
            this.grpBoxChkAssemHndshk = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.threadCommChkAssemHandshake = new MtdComponent.ThreadCommunicationControl();
            this.threadSRUI_ChkAssemHndshk = new AutoProcess.ThreadStepRunUI();
            this.grpBoxChkAssemConn = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.threadCommChkAssemConn = new MtdComponent.ThreadCommunicationControl();
            this.threadSRUI_ChkAssemConn = new AutoProcess.ThreadStepRunUI();
            this.inputLB_Safety_DoorSensor = new IoControl.InputLabel();
            this.inputLB_Safety_EmergencyStop = new IoControl.InputLabel();
            this.inputLB_StartPhyButton = new IoControl.InputLabel();
            this.inputLB_StopPhyButton = new IoControl.InputLabel();
            this.inputLB_PausePhyButton = new IoControl.InputLabel();
            this.inputLB_ResetPhyButton = new IoControl.InputLabel();
            this.outputCB_Safety_GreenLight = new IoControl.OutputCheckBox();
            this.outputCB_Safety_YellowLight = new IoControl.OutputCheckBox();
            this.outputCB_Safety_RedLight = new IoControl.OutputCheckBox();
            this.outputBTN_Safety_Buzzer = new IoControl.OutputButton();
            this.outputCB_StartPhyButtonLamp = new IoControl.OutputCheckBox();
            this.outputCB_StopPhyButtonLamp = new IoControl.OutputCheckBox();
            this.outputCB_PausePhyButtonLamp = new IoControl.OutputCheckBox();
            this.outputCB_ResetPhyButtonLamp = new IoControl.OutputCheckBox();
            this.inputLB_AssemConnect = new IoControl.InputLabel();
            this.nozzleCTRL_ScrewNozzle_2In2Out_Nozzle = new MtdComponent.NozzleControl();
            this.inputLB_AssemHandshake = new IoControl.InputLabel();
            this.inputLB_AssemError = new IoControl.InputLabel();
            this.inputLB_AssemSafe = new IoControl.InputLabel();
            this.inputLB_Feeder2 = new IoControl.InputLabel();
            this.inputLB_Feeder1 = new IoControl.InputLabel();
            this.inputLB_ScrewFinish = new IoControl.InputLabel();
            this.inputLB_ScrewTorque = new IoControl.InputLabel();
            this.inputLB_ScrewStart = new IoControl.InputLabel();
            this.inputLB_ScrewReady = new IoControl.InputLabel();
            this.inputLB_ScrewInverse = new IoControl.InputLabel();
            this.inputLB_ScrewError = new IoControl.InputLabel();
            this.inputLB_NoScrewInHand = new IoControl.InputLabel();
            this.inputLB_ScrewDataFinish = new IoControl.InputLabel();
            this.inputLB_Shelf2 = new IoControl.InputLabel();
            this.inputLB_Shelf1 = new IoControl.InputLabel();
            this.inputLB_Light_Gate_Safety = new IoControl.InputLabel();
            this.inputLB_Shelf3 = new IoControl.InputLabel();
            this.grpBoxBasic = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.pressureSensorLB_Safety_Total_2In_PressureSensor = new MtdComponent.PressureSensorLabel();
            this.grpBoxPhyButton = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.grpBoxAssemComm = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.outputCB_ToAssemError = new IoControl.OutputCheckBox();
            this.outputCB_ToAssemSafe = new IoControl.OutputCheckBox();
            this.outputCB_ToAssemHandshake = new IoControl.OutputCheckBox();
            this.outputCB_ToAssemConn = new IoControl.OutputCheckBox();
            this.grpBoxScrew = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.outputCB_ScrewParam3 = new IoControl.OutputCheckBox();
            this.outputCB_ResetScrew = new IoControl.OutputCheckBox();
            this.outputCB_ScrewParam2 = new IoControl.OutputCheckBox();
            this.outputCB_SetScrewInverse = new IoControl.OutputCheckBox();
            this.outputCB_ScrewParam1 = new IoControl.OutputCheckBox();
            this.outputCB_SetScrewStart = new IoControl.OutputCheckBox();
            this.outputCB_KeepScrewSignal = new IoControl.OutputCheckBox();
            this.cylinderCTRL_Feeder1_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.cylinderCTRL_Feeder2_2In2Out_Cylinder = new MtdComponent.CylinderControl();
            this.grpBoxFeeder = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.grpBoxOthers = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.outputCB_ChgHeadSignal2 = new IoControl.OutputCheckBox();
            this.outputCB_ChgHeadSignal1 = new IoControl.OutputCheckBox();
            this.MessagePage = new System.Windows.Forms.TabPage();
            this.grpBoxPassSetting = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.chbIsUploadSFIS = new MtdLibrary.DisplayControl.Base.MtdViewCheckBox();
            this.chbIsOmniverseEnabled = new MtdLibrary.DisplayControl.Base.MtdViewCheckBox();
            this.SFISMsg_groupBox = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.tbSFISmsg = new MtdLibrary.DisplayControl.Base.MtdViewTextBox();
            this.grpBoxProductType = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.panelCurrent = new MtdLibrary.DisplayControl.Base.MtdViewPanel();
            this.txtCurrentWorkType = new MtdLibrary.DisplayControl.Base.MtdViewTextBox();
            this.lbCurrentWorkType = new MtdLibrary.DisplayControl.Base.MtdViewLabel();
            this.panelColorBlock3 = new MtdLibrary.DisplayControl.Base.MtdViewPanel();
            this.txtSfisChoose = new MtdLibrary.DisplayControl.Base.MtdViewTextBox();
            this.lbSfisChoose = new MtdLibrary.DisplayControl.Base.MtdViewLabel();
            this.panelColorBlock2 = new MtdLibrary.DisplayControl.Base.MtdViewPanel();
            this.txtOmniverseChoose = new MtdLibrary.DisplayControl.Base.MtdViewTextBox();
            this.lbOmniverseChoose = new MtdLibrary.DisplayControl.Base.MtdViewLabel();
            this.panelColorBlock1 = new MtdLibrary.DisplayControl.Base.MtdViewPanel();
            this.txtManualChoose = new MtdLibrary.DisplayControl.Base.MtdViewTextBox();
            this.lbManualChoose = new MtdLibrary.DisplayControl.Base.MtdViewLabel();
            this.screwReaderPage = new System.Windows.Forms.TabPage();
            this.panelPlot = new MtdLibrary.DisplayControl.Base.MtdViewPanel();
            this.grpBoxScrewResultData = new MtdLibrary.DisplayControl.Base.MtdViewGroupBox();
            this.panelScrewResult = new MtdLibrary.DisplayControl.Base.MtdViewPanel();
            this.gridScrewResult = new MtdLibrary.DisplayControl.Base.MtdViewDataGridview();
            this.btnReloadScrewInfo = new MtdLibrary.DisplayControl.Base.MtdViewButton();
            this.imgProcManagerCtrl = new BU18Screw.ImgProcUserInterface.ImgprocManagerUserControl();
            this.screwReader = new BU18Screw.ScrewControllerWithScottPlot();
            this.button1 = new System.Windows.Forms.Button();
            this.tabControl.SuspendLayout();
            this.dioPage.SuspendLayout();
            this.robotPage.SuspendLayout();
            this.cameraAndImgProcPage.SuspendLayout();
            this.alignmentPage.SuspendLayout();
            this.stepTestPage.SuspendLayout();
            this.panelTest.SuspendLayout();
            this.grpBoxScrewPosCal.SuspendLayout();
            this.grpBoxScrewSignal.SuspendLayout();
            this.grpBoxScrewResult.SuspendLayout();
            this.grpBoxScrewProc.SuspendLayout();
            this.grpBoxChkAssemHndshk.SuspendLayout();
            this.grpBoxChkAssemConn.SuspendLayout();
            this.grpBoxBasic.SuspendLayout();
            this.grpBoxPhyButton.SuspendLayout();
            this.grpBoxAssemComm.SuspendLayout();
            this.grpBoxScrew.SuspendLayout();
            this.grpBoxFeeder.SuspendLayout();
            this.grpBoxOthers.SuspendLayout();
            this.MessagePage.SuspendLayout();
            this.grpBoxPassSetting.SuspendLayout();
            this.SFISMsg_groupBox.SuspendLayout();
            this.grpBoxProductType.SuspendLayout();
            this.panelCurrent.SuspendLayout();
            this.panelColorBlock3.SuspendLayout();
            this.panelColorBlock2.SuspendLayout();
            this.panelColorBlock1.SuspendLayout();
            this.screwReaderPage.SuspendLayout();
            this.panelPlot.SuspendLayout();
            this.grpBoxScrewResultData.SuspendLayout();
            this.panelScrewResult.SuspendLayout();
            ((System.ComponentModel.ISupportInitialize)(this.gridScrewResult)).BeginInit();
            this.SuspendLayout();
            // 
            // tabControl
            // 
            this.tabControl.Controls.Add(this.robotPage);
            this.tabControl.Controls.Add(this.cameraAndImgProcPage);
            this.tabControl.Controls.Add(this.barcodePage);
            this.tabControl.Controls.Add(this.screwReaderPage);
            this.tabControl.Controls.Add(this.alignmentPage);
            this.tabControl.Controls.Add(this.MessagePage);
            this.tabControl.Controls.Add(this.stepTestPage);
            this.tabControl.Size = new System.Drawing.Size(945, 887);
            this.tabControl.Controls.SetChildIndex(this.stepTestPage, 0);
            this.tabControl.Controls.SetChildIndex(this.MessagePage, 0);
            this.tabControl.Controls.SetChildIndex(this.alignmentPage, 0);
            this.tabControl.Controls.SetChildIndex(this.screwReaderPage, 0);
            this.tabControl.Controls.SetChildIndex(this.barcodePage, 0);
            this.tabControl.Controls.SetChildIndex(this.cameraAndImgProcPage, 0);
            this.tabControl.Controls.SetChildIndex(this.robotPage, 0);
            this.tabControl.Controls.SetChildIndex(this.dioPage, 0);
            // 
            // dioPage
            // 
            this.dioPage.Controls.Add(this.btnReloadScrewInfo);
            this.dioPage.Controls.Add(this.grpBoxScrewResultData);
            this.dioPage.Controls.Add(this.grpBoxOthers);
            this.dioPage.Controls.Add(this.grpBoxFeeder);
            this.dioPage.Controls.Add(this.grpBoxScrew);
            this.dioPage.Controls.Add(this.grpBoxAssemComm);
            this.dioPage.Controls.Add(this.grpBoxPhyButton);
            this.dioPage.Controls.Add(this.grpBoxBasic);
            this.dioPage.Size = new System.Drawing.Size(937, 858);
            // 
            // robotPage
            // 
            this.robotPage.Controls.Add(this.button1);
            this.robotPage.Controls.Add(this.robotPosTuner);
            this.robotPage.Controls.Add(this.robotUiControl_EpsonRobot);
            this.robotPage.Location = new System.Drawing.Point(4, 25);
            this.robotPage.Name = "robotPage";
            this.robotPage.Padding = new System.Windows.Forms.Padding(3);
            this.robotPage.Size = new System.Drawing.Size(937, 858);
            this.robotPage.TabIndex = 2;
            this.robotPage.Text = "Robot";
            this.robotPage.UseVisualStyleBackColor = true;
            // 
            // robotPosTuner
            // 
            this.robotPosTuner.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.robotPosTuner.Location = new System.Drawing.Point(6, 488);
            this.robotPosTuner.Name = "robotPosTuner";
            this.robotPosTuner.Size = new System.Drawing.Size(510, 175);
            this.robotPosTuner.TabIndex = 1;
            // 
            // robotUiControl_EpsonRobot
            // 
            this.robotUiControl_EpsonRobot.AutoSizeMode = System.Windows.Forms.AutoSizeMode.GrowAndShrink;
            this.robotUiControl_EpsonRobot.Dock = System.Windows.Forms.DockStyle.Top;
            this.robotUiControl_EpsonRobot.ForeColor = System.Drawing.Color.Transparent;
            this.robotUiControl_EpsonRobot.Location = new System.Drawing.Point(3, 3);
            this.robotUiControl_EpsonRobot.Name = "robotUiControl_EpsonRobot";
            this.robotUiControl_EpsonRobot.Size = new System.Drawing.Size(931, 493);
            this.robotUiControl_EpsonRobot.TabIndex = 0;
            // 
            // cameraAndImgProcPage
            // 
            this.cameraAndImgProcPage.Controls.Add(this.mtdViewButton1);
            this.cameraAndImgProcPage.Controls.Add(this.lblVisionReceipe);
            this.cameraAndImgProcPage.Controls.Add(this.cmbVisionReceipe);
            this.cameraAndImgProcPage.Controls.Add(this.tcCCDDisplaySelect);
            this.cameraAndImgProcPage.Controls.Add(this.imgProcManagerCtrl);
            this.cameraAndImgProcPage.Location = new System.Drawing.Point(4, 25);
            this.cameraAndImgProcPage.Name = "cameraAndImgProcPage";
            this.cameraAndImgProcPage.Size = new System.Drawing.Size(937, 858);
            this.cameraAndImgProcPage.TabIndex = 3;
            this.cameraAndImgProcPage.Text = "Camera&ImageProcess";
            this.cameraAndImgProcPage.UseVisualStyleBackColor = true;
            // 
            // mtdViewButton1
            // 
            this.mtdViewButton1.FlatStyle = System.Windows.Forms.FlatStyle.Popup;
            this.mtdViewButton1.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.mtdViewButton1.Location = new System.Drawing.Point(490, 668);
            this.mtdViewButton1.Name = "mtdViewButton1";
            this.mtdViewButton1.Size = new System.Drawing.Size(75, 23);
            this.mtdViewButton1.TabIndex = 5;
            this.mtdViewButton1.Text = "mtdViewButton1";
            this.mtdViewButton1.UseVisualStyleBackColor = true;
            this.mtdViewButton1.Click += new System.EventHandler(this.mtdViewButton1_Click);
            // 
            // lblVisionReceipe
            // 
            this.lblVisionReceipe.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel);
            this.lblVisionReceipe.Location = new System.Drawing.Point(465, 5);
            this.lblVisionReceipe.Name = "lblVisionReceipe";
            this.lblVisionReceipe.Size = new System.Drawing.Size(100, 23);
            this.lblVisionReceipe.TabIndex = 3;
            this.lblVisionReceipe.Text = "Receipe:";
            this.lblVisionReceipe.TextAlign = System.Drawing.ContentAlignment.MiddleRight;
            // 
            // cmbVisionReceipe
            // 
            this.cmbVisionReceipe.DisplayField = null;
            this.cmbVisionReceipe.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.cmbVisionReceipe.FormattingEnabled = true;
            this.cmbVisionReceipe.Location = new System.Drawing.Point(571, 6);
            this.cmbVisionReceipe.Name = "cmbVisionReceipe";
            this.cmbVisionReceipe.Size = new System.Drawing.Size(289, 24);
            this.cmbVisionReceipe.TabIndex = 2;
            this.cmbVisionReceipe.SelectedIndexChanged += new System.EventHandler(this.cmbVisionReceipe_SelectedIndexChanged);
            // 
            // tcCCDDisplaySelect
            // 
            this.tcCCDDisplaySelect.Location = new System.Drawing.Point(9, 4);
            this.tcCCDDisplaySelect.Name = "tcCCDDisplaySelect";
            this.tcCCDDisplaySelect.SelectedIndex = 0;
            this.tcCCDDisplaySelect.Size = new System.Drawing.Size(450, 450);
            this.tcCCDDisplaySelect.TabIndex = 0;
            // 
            // alignmentPage
            // 
            this.alignmentPage.Controls.Add(this.eyeInHandUI);
            this.alignmentPage.Location = new System.Drawing.Point(4, 25);
            this.alignmentPage.Name = "alignmentPage";
            this.alignmentPage.Size = new System.Drawing.Size(937, 858);
            this.alignmentPage.TabIndex = 4;
            this.alignmentPage.Text = "Alignment";
            this.alignmentPage.UseVisualStyleBackColor = true;
            // 
            // eyeInHandUI
            // 
            this.eyeInHandUI.AlignmentName = "EyeInHand";
            this.eyeInHandUI.Location = new System.Drawing.Point(8, 75);
            this.eyeInHandUI.Margin = new System.Windows.Forms.Padding(3, 4, 3, 4);
            this.eyeInHandUI.Name = "eyeInHandUI";
            this.eyeInHandUI.Size = new System.Drawing.Size(216, 361);
            this.eyeInHandUI.TabIndex = 0;
            // 
            // barcodePage
            // 
            this.barcodePage.Location = new System.Drawing.Point(4, 25);
            this.barcodePage.Name = "barcodePage";
            this.barcodePage.Size = new System.Drawing.Size(937, 858);
            this.barcodePage.TabIndex = 5;
            this.barcodePage.Text = "Barcode";
            this.barcodePage.UseVisualStyleBackColor = true;
            // 
            // stepTestPage
            // 
            this.stepTestPage.Controls.Add(this.panelTest);
            this.stepTestPage.Location = new System.Drawing.Point(4, 25);
            this.stepTestPage.Name = "stepTestPage";
            this.stepTestPage.Size = new System.Drawing.Size(937, 858);
            this.stepTestPage.TabIndex = 6;
            this.stepTestPage.Text = "Test";
            this.stepTestPage.UseVisualStyleBackColor = true;
            // 
            // panelTest
            // 
            this.panelTest.AutoScroll = true;
            this.panelTest.Controls.Add(this.grpBoxScrewPosCal);
            this.panelTest.Controls.Add(this.grpBoxScrewSignal);
            this.panelTest.Controls.Add(this.grpBoxScrewResult);
            this.panelTest.Controls.Add(this.grpBoxScrewProc);
            this.panelTest.Controls.Add(this.grpBoxChkAssemHndshk);
            this.panelTest.Controls.Add(this.grpBoxChkAssemConn);
            this.panelTest.Dock = System.Windows.Forms.DockStyle.Fill;
            this.panelTest.Location = new System.Drawing.Point(0, 0);
            this.panelTest.Name = "panelTest";
            this.panelTest.Padding = new System.Windows.Forms.Padding(5);
            this.panelTest.Size = new System.Drawing.Size(937, 858);
            this.panelTest.TabIndex = 0;
            // 
            // grpBoxScrewPosCal
            // 
            this.grpBoxScrewPosCal.Controls.Add(this.threadSRUI_ScrewPosCal);
            this.grpBoxScrewPosCal.Dock = System.Windows.Forms.DockStyle.Top;
            this.grpBoxScrewPosCal.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxScrewPosCal.Location = new System.Drawing.Point(5, 705);
            this.grpBoxScrewPosCal.Name = "grpBoxScrewPosCal";
            this.grpBoxScrewPosCal.Padding = new System.Windows.Forms.Padding(0);
            this.grpBoxScrewPosCal.Size = new System.Drawing.Size(927, 140);
            this.grpBoxScrewPosCal.TabIndex = 5;
            this.grpBoxScrewPosCal.TabStop = false;
            this.grpBoxScrewPosCal.Text = "Screw Position Calculate";
            this.grpBoxScrewPosCal.Visible = false;
            // 
            // threadSRUI_ScrewPosCal
            // 
            this.threadSRUI_ScrewPosCal.Dock = System.Windows.Forms.DockStyle.Left;
            this.threadSRUI_ScrewPosCal.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.threadSRUI_ScrewPosCal.Location = new System.Drawing.Point(0, 16);
            this.threadSRUI_ScrewPosCal.Name = "threadSRUI_ScrewPosCal";
            this.threadSRUI_ScrewPosCal.Size = new System.Drawing.Size(418, 124);
            this.threadSRUI_ScrewPosCal.TabIndex = 0;
            // 
            // grpBoxScrewSignal
            // 
            this.grpBoxScrewSignal.Controls.Add(this.threadSRUI_ScrewSignal);
            this.grpBoxScrewSignal.Dock = System.Windows.Forms.DockStyle.Top;
            this.grpBoxScrewSignal.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxScrewSignal.Location = new System.Drawing.Point(5, 565);
            this.grpBoxScrewSignal.Name = "grpBoxScrewSignal";
            this.grpBoxScrewSignal.Padding = new System.Windows.Forms.Padding(0);
            this.grpBoxScrewSignal.Size = new System.Drawing.Size(927, 140);
            this.grpBoxScrewSignal.TabIndex = 4;
            this.grpBoxScrewSignal.TabStop = false;
            this.grpBoxScrewSignal.Text = "Screw Signal";
            // 
            // threadSRUI_ScrewSignal
            // 
            this.threadSRUI_ScrewSignal.Dock = System.Windows.Forms.DockStyle.Left;
            this.threadSRUI_ScrewSignal.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.threadSRUI_ScrewSignal.Location = new System.Drawing.Point(0, 16);
            this.threadSRUI_ScrewSignal.Name = "threadSRUI_ScrewSignal";
            this.threadSRUI_ScrewSignal.Size = new System.Drawing.Size(418, 124);
            this.threadSRUI_ScrewSignal.TabIndex = 0;
            // 
            // grpBoxScrewResult
            // 
            this.grpBoxScrewResult.Controls.Add(this.threadSRUI_ScrewResult);
            this.grpBoxScrewResult.Dock = System.Windows.Forms.DockStyle.Top;
            this.grpBoxScrewResult.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxScrewResult.Location = new System.Drawing.Point(5, 425);
            this.grpBoxScrewResult.Name = "grpBoxScrewResult";
            this.grpBoxScrewResult.Padding = new System.Windows.Forms.Padding(0);
            this.grpBoxScrewResult.Size = new System.Drawing.Size(927, 140);
            this.grpBoxScrewResult.TabIndex = 3;
            this.grpBoxScrewResult.TabStop = false;
            this.grpBoxScrewResult.Text = "Screw Result";
            // 
            // threadSRUI_ScrewResult
            // 
            this.threadSRUI_ScrewResult.Dock = System.Windows.Forms.DockStyle.Left;
            this.threadSRUI_ScrewResult.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.threadSRUI_ScrewResult.Location = new System.Drawing.Point(0, 16);
            this.threadSRUI_ScrewResult.Name = "threadSRUI_ScrewResult";
            this.threadSRUI_ScrewResult.Size = new System.Drawing.Size(418, 124);
            this.threadSRUI_ScrewResult.TabIndex = 0;
            // 
            // grpBoxScrewProc
            // 
            this.grpBoxScrewProc.Controls.Add(this.threadSRUI_Screw);
            this.grpBoxScrewProc.Dock = System.Windows.Forms.DockStyle.Top;
            this.grpBoxScrewProc.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxScrewProc.Location = new System.Drawing.Point(5, 285);
            this.grpBoxScrewProc.Name = "grpBoxScrewProc";
            this.grpBoxScrewProc.Padding = new System.Windows.Forms.Padding(0);
            this.grpBoxScrewProc.Size = new System.Drawing.Size(927, 140);
            this.grpBoxScrewProc.TabIndex = 2;
            this.grpBoxScrewProc.TabStop = false;
            this.grpBoxScrewProc.Text = "Screw Process";
            // 
            // threadSRUI_Screw
            // 
            this.threadSRUI_Screw.Dock = System.Windows.Forms.DockStyle.Left;
            this.threadSRUI_Screw.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.threadSRUI_Screw.Location = new System.Drawing.Point(0, 16);
            this.threadSRUI_Screw.Name = "threadSRUI_Screw";
            this.threadSRUI_Screw.Size = new System.Drawing.Size(418, 124);
            this.threadSRUI_Screw.TabIndex = 0;
            // 
            // grpBoxChkAssemHndshk
            // 
            this.grpBoxChkAssemHndshk.Controls.Add(this.threadCommChkAssemHandshake);
            this.grpBoxChkAssemHndshk.Controls.Add(this.threadSRUI_ChkAssemHndshk);
            this.grpBoxChkAssemHndshk.Dock = System.Windows.Forms.DockStyle.Top;
            this.grpBoxChkAssemHndshk.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxChkAssemHndshk.Location = new System.Drawing.Point(5, 145);
            this.grpBoxChkAssemHndshk.Name = "grpBoxChkAssemHndshk";
            this.grpBoxChkAssemHndshk.Padding = new System.Windows.Forms.Padding(0);
            this.grpBoxChkAssemHndshk.Size = new System.Drawing.Size(927, 140);
            this.grpBoxChkAssemHndshk.TabIndex = 1;
            this.grpBoxChkAssemHndshk.TabStop = false;
            this.grpBoxChkAssemHndshk.Text = "Check Assembly Handshake";
            // 
            // threadCommChkAssemHandshake
            // 
            this.threadCommChkAssemHandshake.Location = new System.Drawing.Point(424, 33);
            this.threadCommChkAssemHandshake.Name = "threadCommChkAssemHandshake";
            this.threadCommChkAssemHandshake.Size = new System.Drawing.Size(216, 59);
            this.threadCommChkAssemHandshake.TabIndex = 2;
            this.threadCommChkAssemHandshake.ThreadName = "";
            // 
            // threadSRUI_ChkAssemHndshk
            // 
            this.threadSRUI_ChkAssemHndshk.Dock = System.Windows.Forms.DockStyle.Left;
            this.threadSRUI_ChkAssemHndshk.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.threadSRUI_ChkAssemHndshk.Location = new System.Drawing.Point(0, 16);
            this.threadSRUI_ChkAssemHndshk.Name = "threadSRUI_ChkAssemHndshk";
            this.threadSRUI_ChkAssemHndshk.Size = new System.Drawing.Size(418, 124);
            this.threadSRUI_ChkAssemHndshk.TabIndex = 0;
            // 
            // grpBoxChkAssemConn
            // 
            this.grpBoxChkAssemConn.Controls.Add(this.threadCommChkAssemConn);
            this.grpBoxChkAssemConn.Controls.Add(this.threadSRUI_ChkAssemConn);
            this.grpBoxChkAssemConn.Dock = System.Windows.Forms.DockStyle.Top;
            this.grpBoxChkAssemConn.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxChkAssemConn.Location = new System.Drawing.Point(5, 5);
            this.grpBoxChkAssemConn.Name = "grpBoxChkAssemConn";
            this.grpBoxChkAssemConn.Padding = new System.Windows.Forms.Padding(0);
            this.grpBoxChkAssemConn.Size = new System.Drawing.Size(927, 140);
            this.grpBoxChkAssemConn.TabIndex = 0;
            this.grpBoxChkAssemConn.TabStop = false;
            this.grpBoxChkAssemConn.Text = "Check Assembly Connection";
            // 
            // threadCommChkAssemConn
            // 
            this.threadCommChkAssemConn.Location = new System.Drawing.Point(424, 34);
            this.threadCommChkAssemConn.Name = "threadCommChkAssemConn";
            this.threadCommChkAssemConn.Size = new System.Drawing.Size(216, 59);
            this.threadCommChkAssemConn.TabIndex = 1;
            this.threadCommChkAssemConn.ThreadName = "";
            // 
            // threadSRUI_ChkAssemConn
            // 
            this.threadSRUI_ChkAssemConn.Dock = System.Windows.Forms.DockStyle.Left;
            this.threadSRUI_ChkAssemConn.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.threadSRUI_ChkAssemConn.Location = new System.Drawing.Point(0, 16);
            this.threadSRUI_ChkAssemConn.Name = "threadSRUI_ChkAssemConn";
            this.threadSRUI_ChkAssemConn.Size = new System.Drawing.Size(418, 124);
            this.threadSRUI_ChkAssemConn.TabIndex = 0;
            // 
            // inputLB_Safety_DoorSensor
            // 
            this.inputLB_Safety_DoorSensor.InputLabelText = "門檢";
            this.inputLB_Safety_DoorSensor.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Safety_DoorSensor.Location = new System.Drawing.Point(12, 18);
            this.inputLB_Safety_DoorSensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Safety_DoorSensor.Name = "inputLB_Safety_DoorSensor";
            this.inputLB_Safety_DoorSensor.OffColor = System.Drawing.Color.Red;
            this.inputLB_Safety_DoorSensor.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Safety_DoorSensor.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Safety_DoorSensor.TabIndex = 0;
            // 
            // inputLB_Safety_EmergencyStop
            // 
            this.inputLB_Safety_EmergencyStop.InputLabelText = "急停";
            this.inputLB_Safety_EmergencyStop.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Safety_EmergencyStop.Location = new System.Drawing.Point(12, 52);
            this.inputLB_Safety_EmergencyStop.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Safety_EmergencyStop.Name = "inputLB_Safety_EmergencyStop";
            this.inputLB_Safety_EmergencyStop.OffColor = System.Drawing.Color.Red;
            this.inputLB_Safety_EmergencyStop.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Safety_EmergencyStop.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Safety_EmergencyStop.TabIndex = 1;
            // 
            // inputLB_StartPhyButton
            // 
            this.inputLB_StartPhyButton.InputLabelText = "啟動按鈕";
            this.inputLB_StartPhyButton.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_StartPhyButton.Location = new System.Drawing.Point(12, 18);
            this.inputLB_StartPhyButton.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_StartPhyButton.Name = "inputLB_StartPhyButton";
            this.inputLB_StartPhyButton.OffColor = System.Drawing.Color.Red;
            this.inputLB_StartPhyButton.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_StartPhyButton.Size = new System.Drawing.Size(150, 30);
            this.inputLB_StartPhyButton.TabIndex = 2;
            // 
            // inputLB_StopPhyButton
            // 
            this.inputLB_StopPhyButton.InputLabelText = "停止按鈕";
            this.inputLB_StopPhyButton.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_StopPhyButton.Location = new System.Drawing.Point(12, 52);
            this.inputLB_StopPhyButton.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_StopPhyButton.Name = "inputLB_StopPhyButton";
            this.inputLB_StopPhyButton.OffColor = System.Drawing.Color.Red;
            this.inputLB_StopPhyButton.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_StopPhyButton.Size = new System.Drawing.Size(150, 30);
            this.inputLB_StopPhyButton.TabIndex = 3;
            // 
            // inputLB_PausePhyButton
            // 
            this.inputLB_PausePhyButton.InputLabelText = "暫停按鈕";
            this.inputLB_PausePhyButton.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_PausePhyButton.Location = new System.Drawing.Point(12, 86);
            this.inputLB_PausePhyButton.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_PausePhyButton.Name = "inputLB_PausePhyButton";
            this.inputLB_PausePhyButton.OffColor = System.Drawing.Color.Red;
            this.inputLB_PausePhyButton.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_PausePhyButton.Size = new System.Drawing.Size(150, 30);
            this.inputLB_PausePhyButton.TabIndex = 4;
            // 
            // inputLB_ResetPhyButton
            // 
            this.inputLB_ResetPhyButton.InputLabelText = "復位按鈕";
            this.inputLB_ResetPhyButton.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_ResetPhyButton.Location = new System.Drawing.Point(12, 120);
            this.inputLB_ResetPhyButton.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_ResetPhyButton.Name = "inputLB_ResetPhyButton";
            this.inputLB_ResetPhyButton.OffColor = System.Drawing.Color.Red;
            this.inputLB_ResetPhyButton.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_ResetPhyButton.Size = new System.Drawing.Size(150, 30);
            this.inputLB_ResetPhyButton.TabIndex = 5;
            // 
            // outputCB_Safety_GreenLight
            // 
            this.outputCB_Safety_GreenLight.Location = new System.Drawing.Point(166, 18);
            this.outputCB_Safety_GreenLight.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Safety_GreenLight.Name = "outputCB_Safety_GreenLight";
            this.outputCB_Safety_GreenLight.OutputCheckBoxOffText = "";
            this.outputCB_Safety_GreenLight.OutputCheckBoxOnText = "";
            this.outputCB_Safety_GreenLight.OutputCheckBoxText = "綠燈";
            this.outputCB_Safety_GreenLight.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Safety_GreenLight.Size = new System.Drawing.Size(150, 30);
            this.outputCB_Safety_GreenLight.TabIndex = 6;
            // 
            // outputCB_Safety_YellowLight
            // 
            this.outputCB_Safety_YellowLight.Location = new System.Drawing.Point(166, 52);
            this.outputCB_Safety_YellowLight.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Safety_YellowLight.Name = "outputCB_Safety_YellowLight";
            this.outputCB_Safety_YellowLight.OutputCheckBoxOffText = "";
            this.outputCB_Safety_YellowLight.OutputCheckBoxOnText = "";
            this.outputCB_Safety_YellowLight.OutputCheckBoxText = "黃燈";
            this.outputCB_Safety_YellowLight.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Safety_YellowLight.Size = new System.Drawing.Size(150, 30);
            this.outputCB_Safety_YellowLight.TabIndex = 7;
            // 
            // outputCB_Safety_RedLight
            // 
            this.outputCB_Safety_RedLight.Location = new System.Drawing.Point(166, 86);
            this.outputCB_Safety_RedLight.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_Safety_RedLight.Name = "outputCB_Safety_RedLight";
            this.outputCB_Safety_RedLight.OutputCheckBoxOffText = "";
            this.outputCB_Safety_RedLight.OutputCheckBoxOnText = "";
            this.outputCB_Safety_RedLight.OutputCheckBoxText = "紅燈";
            this.outputCB_Safety_RedLight.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_Safety_RedLight.Size = new System.Drawing.Size(150, 30);
            this.outputCB_Safety_RedLight.TabIndex = 8;
            // 
            // outputBTN_Safety_Buzzer
            // 
            this.outputBTN_Safety_Buzzer.Location = new System.Drawing.Point(166, 120);
            this.outputBTN_Safety_Buzzer.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.outputBTN_Safety_Buzzer.Name = "outputBTN_Safety_Buzzer";
            this.outputBTN_Safety_Buzzer.OutputButtonText = "蜂鳴器";
            this.outputBTN_Safety_Buzzer.PulseTime = 500;
            this.outputBTN_Safety_Buzzer.Size = new System.Drawing.Size(150, 30);
            this.outputBTN_Safety_Buzzer.TabIndex = 9;
            // 
            // outputCB_StartPhyButtonLamp
            // 
            this.outputCB_StartPhyButtonLamp.Location = new System.Drawing.Point(166, 18);
            this.outputCB_StartPhyButtonLamp.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_StartPhyButtonLamp.Name = "outputCB_StartPhyButtonLamp";
            this.outputCB_StartPhyButtonLamp.OutputCheckBoxOffText = "OFF";
            this.outputCB_StartPhyButtonLamp.OutputCheckBoxOnText = "ON";
            this.outputCB_StartPhyButtonLamp.OutputCheckBoxText = "啟動按鈕燈";
            this.outputCB_StartPhyButtonLamp.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_StartPhyButtonLamp.Size = new System.Drawing.Size(150, 30);
            this.outputCB_StartPhyButtonLamp.TabIndex = 10;
            // 
            // outputCB_StopPhyButtonLamp
            // 
            this.outputCB_StopPhyButtonLamp.Location = new System.Drawing.Point(166, 52);
            this.outputCB_StopPhyButtonLamp.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_StopPhyButtonLamp.Name = "outputCB_StopPhyButtonLamp";
            this.outputCB_StopPhyButtonLamp.OutputCheckBoxOffText = "OFF";
            this.outputCB_StopPhyButtonLamp.OutputCheckBoxOnText = "ON";
            this.outputCB_StopPhyButtonLamp.OutputCheckBoxText = "停止按鈕燈";
            this.outputCB_StopPhyButtonLamp.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_StopPhyButtonLamp.Size = new System.Drawing.Size(150, 30);
            this.outputCB_StopPhyButtonLamp.TabIndex = 11;
            // 
            // outputCB_PausePhyButtonLamp
            // 
            this.outputCB_PausePhyButtonLamp.Location = new System.Drawing.Point(166, 86);
            this.outputCB_PausePhyButtonLamp.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_PausePhyButtonLamp.Name = "outputCB_PausePhyButtonLamp";
            this.outputCB_PausePhyButtonLamp.OutputCheckBoxOffText = "OFF";
            this.outputCB_PausePhyButtonLamp.OutputCheckBoxOnText = "ON";
            this.outputCB_PausePhyButtonLamp.OutputCheckBoxText = "暫停按鈕燈";
            this.outputCB_PausePhyButtonLamp.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_PausePhyButtonLamp.Size = new System.Drawing.Size(150, 30);
            this.outputCB_PausePhyButtonLamp.TabIndex = 12;
            // 
            // outputCB_ResetPhyButtonLamp
            // 
            this.outputCB_ResetPhyButtonLamp.Location = new System.Drawing.Point(166, 120);
            this.outputCB_ResetPhyButtonLamp.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_ResetPhyButtonLamp.Name = "outputCB_ResetPhyButtonLamp";
            this.outputCB_ResetPhyButtonLamp.OutputCheckBoxOffText = "OFF";
            this.outputCB_ResetPhyButtonLamp.OutputCheckBoxOnText = "ON";
            this.outputCB_ResetPhyButtonLamp.OutputCheckBoxText = "復位按鈕燈";
            this.outputCB_ResetPhyButtonLamp.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_ResetPhyButtonLamp.Size = new System.Drawing.Size(150, 30);
            this.outputCB_ResetPhyButtonLamp.TabIndex = 13;
            // 
            // inputLB_AssemConnect
            // 
            this.inputLB_AssemConnect.InputLabelText = "組裝機連線";
            this.inputLB_AssemConnect.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_AssemConnect.Location = new System.Drawing.Point(12, 18);
            this.inputLB_AssemConnect.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_AssemConnect.Name = "inputLB_AssemConnect";
            this.inputLB_AssemConnect.OffColor = System.Drawing.Color.Gray;
            this.inputLB_AssemConnect.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_AssemConnect.Size = new System.Drawing.Size(150, 30);
            this.inputLB_AssemConnect.TabIndex = 14;
            // 
            // nozzleCTRL_ScrewNozzle_2In2Out_Nozzle
            // 
            this.nozzleCTRL_ScrewNozzle_2In2Out_Nozzle.BreakVacuumText = "破";
            this.nozzleCTRL_ScrewNozzle_2In2Out_Nozzle.Location = new System.Drawing.Point(13, 256);
            this.nozzleCTRL_ScrewNozzle_2In2Out_Nozzle.Margin = new System.Windows.Forms.Padding(2);
            this.nozzleCTRL_ScrewNozzle_2In2Out_Nozzle.Name = "nozzleCTRL_ScrewNozzle_2In2Out_Nozzle";
            this.nozzleCTRL_ScrewNozzle_2In2Out_Nozzle.NozzleDisplayText = "螺絲吸嘴";
            this.nozzleCTRL_ScrewNozzle_2In2Out_Nozzle.Size = new System.Drawing.Size(150, 64);
            this.nozzleCTRL_ScrewNozzle_2In2Out_Nozzle.TabIndex = 15;
            this.nozzleCTRL_ScrewNozzle_2In2Out_Nozzle.VacuumText = "吸";
            // 
            // inputLB_AssemHandshake
            // 
            this.inputLB_AssemHandshake.InputLabelText = "組裝機交握";
            this.inputLB_AssemHandshake.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_AssemHandshake.Location = new System.Drawing.Point(12, 52);
            this.inputLB_AssemHandshake.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_AssemHandshake.Name = "inputLB_AssemHandshake";
            this.inputLB_AssemHandshake.OffColor = System.Drawing.Color.Gray;
            this.inputLB_AssemHandshake.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_AssemHandshake.Size = new System.Drawing.Size(150, 30);
            this.inputLB_AssemHandshake.TabIndex = 16;
            // 
            // inputLB_AssemError
            // 
            this.inputLB_AssemError.InputLabelText = "組裝機錯誤";
            this.inputLB_AssemError.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_AssemError.Location = new System.Drawing.Point(12, 120);
            this.inputLB_AssemError.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_AssemError.Name = "inputLB_AssemError";
            this.inputLB_AssemError.OffColor = System.Drawing.Color.Gray;
            this.inputLB_AssemError.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_AssemError.Size = new System.Drawing.Size(150, 30);
            this.inputLB_AssemError.TabIndex = 18;
            // 
            // inputLB_AssemSafe
            // 
            this.inputLB_AssemSafe.InputLabelText = "組裝機安全";
            this.inputLB_AssemSafe.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_AssemSafe.Location = new System.Drawing.Point(12, 86);
            this.inputLB_AssemSafe.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_AssemSafe.Name = "inputLB_AssemSafe";
            this.inputLB_AssemSafe.OffColor = System.Drawing.Color.Gray;
            this.inputLB_AssemSafe.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_AssemSafe.Size = new System.Drawing.Size(150, 30);
            this.inputLB_AssemSafe.TabIndex = 17;
            // 
            // inputLB_Feeder2
            // 
            this.inputLB_Feeder2.InputLabelText = "供料機2號有料";
            this.inputLB_Feeder2.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Feeder2.Location = new System.Drawing.Point(166, 18);
            this.inputLB_Feeder2.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Feeder2.Name = "inputLB_Feeder2";
            this.inputLB_Feeder2.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Feeder2.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Feeder2.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Feeder2.TabIndex = 20;
            // 
            // inputLB_Feeder1
            // 
            this.inputLB_Feeder1.InputLabelText = "供料機1號有料";
            this.inputLB_Feeder1.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Feeder1.Location = new System.Drawing.Point(12, 18);
            this.inputLB_Feeder1.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Feeder1.Name = "inputLB_Feeder1";
            this.inputLB_Feeder1.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Feeder1.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Feeder1.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Feeder1.TabIndex = 19;
            // 
            // inputLB_ScrewFinish
            // 
            this.inputLB_ScrewFinish.InputLabelText = "起子鎖附完成";
            this.inputLB_ScrewFinish.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_ScrewFinish.Location = new System.Drawing.Point(12, 52);
            this.inputLB_ScrewFinish.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_ScrewFinish.Name = "inputLB_ScrewFinish";
            this.inputLB_ScrewFinish.OffColor = System.Drawing.Color.Gray;
            this.inputLB_ScrewFinish.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_ScrewFinish.Size = new System.Drawing.Size(150, 30);
            this.inputLB_ScrewFinish.TabIndex = 22;
            // 
            // inputLB_ScrewTorque
            // 
            this.inputLB_ScrewTorque.InputLabelText = "起子扭力上升";
            this.inputLB_ScrewTorque.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_ScrewTorque.Location = new System.Drawing.Point(12, 18);
            this.inputLB_ScrewTorque.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_ScrewTorque.Name = "inputLB_ScrewTorque";
            this.inputLB_ScrewTorque.OffColor = System.Drawing.Color.Gray;
            this.inputLB_ScrewTorque.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_ScrewTorque.Size = new System.Drawing.Size(150, 30);
            this.inputLB_ScrewTorque.TabIndex = 21;
            // 
            // inputLB_ScrewStart
            // 
            this.inputLB_ScrewStart.InputLabelText = "起子啟動";
            this.inputLB_ScrewStart.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_ScrewStart.Location = new System.Drawing.Point(12, 120);
            this.inputLB_ScrewStart.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_ScrewStart.Name = "inputLB_ScrewStart";
            this.inputLB_ScrewStart.OffColor = System.Drawing.Color.Gray;
            this.inputLB_ScrewStart.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_ScrewStart.Size = new System.Drawing.Size(150, 30);
            this.inputLB_ScrewStart.TabIndex = 24;
            // 
            // inputLB_ScrewReady
            // 
            this.inputLB_ScrewReady.InputLabelText = "起子就緒";
            this.inputLB_ScrewReady.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_ScrewReady.Location = new System.Drawing.Point(12, 86);
            this.inputLB_ScrewReady.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_ScrewReady.Name = "inputLB_ScrewReady";
            this.inputLB_ScrewReady.OffColor = System.Drawing.Color.Gray;
            this.inputLB_ScrewReady.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_ScrewReady.Size = new System.Drawing.Size(150, 30);
            this.inputLB_ScrewReady.TabIndex = 23;
            // 
            // inputLB_ScrewInverse
            // 
            this.inputLB_ScrewInverse.InputLabelText = "起子反轉";
            this.inputLB_ScrewInverse.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_ScrewInverse.Location = new System.Drawing.Point(12, 188);
            this.inputLB_ScrewInverse.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_ScrewInverse.Name = "inputLB_ScrewInverse";
            this.inputLB_ScrewInverse.OffColor = System.Drawing.Color.Gray;
            this.inputLB_ScrewInverse.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_ScrewInverse.Size = new System.Drawing.Size(150, 30);
            this.inputLB_ScrewInverse.TabIndex = 26;
            // 
            // inputLB_ScrewError
            // 
            this.inputLB_ScrewError.InputLabelText = "起子錯誤";
            this.inputLB_ScrewError.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_ScrewError.Location = new System.Drawing.Point(12, 154);
            this.inputLB_ScrewError.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_ScrewError.Name = "inputLB_ScrewError";
            this.inputLB_ScrewError.OffColor = System.Drawing.Color.Gray;
            this.inputLB_ScrewError.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_ScrewError.Size = new System.Drawing.Size(150, 30);
            this.inputLB_ScrewError.TabIndex = 25;
            // 
            // inputLB_NoScrewInHand
            // 
            this.inputLB_NoScrewInHand.InputLabelText = "手臂上沒起子";
            this.inputLB_NoScrewInHand.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_NoScrewInHand.Location = new System.Drawing.Point(12, 18);
            this.inputLB_NoScrewInHand.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_NoScrewInHand.Name = "inputLB_NoScrewInHand";
            this.inputLB_NoScrewInHand.OffColor = System.Drawing.Color.Gray;
            this.inputLB_NoScrewInHand.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_NoScrewInHand.Size = new System.Drawing.Size(150, 30);
            this.inputLB_NoScrewInHand.TabIndex = 28;
            // 
            // inputLB_ScrewDataFinish
            // 
            this.inputLB_ScrewDataFinish.ImeMode = System.Windows.Forms.ImeMode.NoControl;
            this.inputLB_ScrewDataFinish.InputLabelText = "起子計數完成";
            this.inputLB_ScrewDataFinish.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_ScrewDataFinish.Location = new System.Drawing.Point(12, 222);
            this.inputLB_ScrewDataFinish.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_ScrewDataFinish.Name = "inputLB_ScrewDataFinish";
            this.inputLB_ScrewDataFinish.OffColor = System.Drawing.Color.Gray;
            this.inputLB_ScrewDataFinish.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_ScrewDataFinish.Size = new System.Drawing.Size(150, 30);
            this.inputLB_ScrewDataFinish.TabIndex = 27;
            // 
            // inputLB_Shelf2
            // 
            this.inputLB_Shelf2.InputLabelText = "接近開關2";
            this.inputLB_Shelf2.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Shelf2.Location = new System.Drawing.Point(12, 86);
            this.inputLB_Shelf2.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Shelf2.Name = "inputLB_Shelf2";
            this.inputLB_Shelf2.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Shelf2.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Shelf2.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Shelf2.TabIndex = 30;
            // 
            // inputLB_Shelf1
            // 
            this.inputLB_Shelf1.InputLabelText = "接近開關1";
            this.inputLB_Shelf1.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Shelf1.Location = new System.Drawing.Point(12, 52);
            this.inputLB_Shelf1.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Shelf1.Name = "inputLB_Shelf1";
            this.inputLB_Shelf1.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Shelf1.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Shelf1.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Shelf1.TabIndex = 29;
            // 
            // inputLB_Light_Gate_Safety
            // 
            this.inputLB_Light_Gate_Safety.InputLabelText = "光柵";
            this.inputLB_Light_Gate_Safety.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Light_Gate_Safety.Location = new System.Drawing.Point(12, 154);
            this.inputLB_Light_Gate_Safety.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Light_Gate_Safety.Name = "inputLB_Light_Gate_Safety";
            this.inputLB_Light_Gate_Safety.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Light_Gate_Safety.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Light_Gate_Safety.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Light_Gate_Safety.TabIndex = 32;
            // 
            // inputLB_Shelf3
            // 
            this.inputLB_Shelf3.InputLabelText = "接近開關3";
            this.inputLB_Shelf3.InputLabelTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.inputLB_Shelf3.Location = new System.Drawing.Point(12, 120);
            this.inputLB_Shelf3.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.inputLB_Shelf3.Name = "inputLB_Shelf3";
            this.inputLB_Shelf3.OffColor = System.Drawing.Color.Gray;
            this.inputLB_Shelf3.OnColor = System.Drawing.Color.ForestGreen;
            this.inputLB_Shelf3.Size = new System.Drawing.Size(150, 30);
            this.inputLB_Shelf3.TabIndex = 31;
            // 
            // grpBoxBasic
            // 
            this.grpBoxBasic.Controls.Add(this.pressureSensorLB_Safety_Total_2In_PressureSensor);
            this.grpBoxBasic.Controls.Add(this.outputBTN_Safety_Buzzer);
            this.grpBoxBasic.Controls.Add(this.inputLB_Safety_DoorSensor);
            this.grpBoxBasic.Controls.Add(this.inputLB_Safety_EmergencyStop);
            this.grpBoxBasic.Controls.Add(this.outputCB_Safety_GreenLight);
            this.grpBoxBasic.Controls.Add(this.outputCB_Safety_YellowLight);
            this.grpBoxBasic.Controls.Add(this.outputCB_Safety_RedLight);
            this.grpBoxBasic.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxBasic.Location = new System.Drawing.Point(16, 6);
            this.grpBoxBasic.Name = "grpBoxBasic";
            this.grpBoxBasic.Padding = new System.Windows.Forms.Padding(0);
            this.grpBoxBasic.Size = new System.Drawing.Size(322, 159);
            this.grpBoxBasic.TabIndex = 33;
            this.grpBoxBasic.TabStop = false;
            this.grpBoxBasic.Text = "Basic";
            // 
            // pressureSensorLB_Safety_Total_2In_PressureSensor
            // 
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.LabelText = "總氣源";
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.Location = new System.Drawing.Point(12, 86);
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.Margin = new System.Windows.Forms.Padding(2, 2, 2, 2);
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.Name = "pressureSensorLB_Safety_Total_2In_PressureSensor";
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.NothingColor = System.Drawing.Color.Gray;
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.Size = new System.Drawing.Size(150, 30);
            this.pressureSensorLB_Safety_Total_2In_PressureSensor.TabIndex = 34;
            // 
            // grpBoxPhyButton
            // 
            this.grpBoxPhyButton.Controls.Add(this.inputLB_StartPhyButton);
            this.grpBoxPhyButton.Controls.Add(this.inputLB_StopPhyButton);
            this.grpBoxPhyButton.Controls.Add(this.inputLB_PausePhyButton);
            this.grpBoxPhyButton.Controls.Add(this.inputLB_ResetPhyButton);
            this.grpBoxPhyButton.Controls.Add(this.outputCB_StartPhyButtonLamp);
            this.grpBoxPhyButton.Controls.Add(this.outputCB_StopPhyButtonLamp);
            this.grpBoxPhyButton.Controls.Add(this.outputCB_PausePhyButtonLamp);
            this.grpBoxPhyButton.Controls.Add(this.outputCB_ResetPhyButtonLamp);
            this.grpBoxPhyButton.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxPhyButton.Location = new System.Drawing.Point(16, 172);
            this.grpBoxPhyButton.Name = "grpBoxPhyButton";
            this.grpBoxPhyButton.Padding = new System.Windows.Forms.Padding(0);
            this.grpBoxPhyButton.Size = new System.Drawing.Size(322, 165);
            this.grpBoxPhyButton.TabIndex = 34;
            this.grpBoxPhyButton.TabStop = false;
            this.grpBoxPhyButton.Text = "Phyical Button";
            // 
            // grpBoxAssemComm
            // 
            this.grpBoxAssemComm.Controls.Add(this.outputCB_ToAssemError);
            this.grpBoxAssemComm.Controls.Add(this.inputLB_AssemConnect);
            this.grpBoxAssemComm.Controls.Add(this.outputCB_ToAssemSafe);
            this.grpBoxAssemComm.Controls.Add(this.inputLB_AssemHandshake);
            this.grpBoxAssemComm.Controls.Add(this.outputCB_ToAssemHandshake);
            this.grpBoxAssemComm.Controls.Add(this.inputLB_AssemSafe);
            this.grpBoxAssemComm.Controls.Add(this.outputCB_ToAssemConn);
            this.grpBoxAssemComm.Controls.Add(this.inputLB_AssemError);
            this.grpBoxAssemComm.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxAssemComm.Location = new System.Drawing.Point(344, 6);
            this.grpBoxAssemComm.Name = "grpBoxAssemComm";
            this.grpBoxAssemComm.Padding = new System.Windows.Forms.Padding(0);
            this.grpBoxAssemComm.Size = new System.Drawing.Size(322, 159);
            this.grpBoxAssemComm.TabIndex = 35;
            this.grpBoxAssemComm.TabStop = false;
            this.grpBoxAssemComm.Text = "Communication";
            // 
            // outputCB_ToAssemError
            // 
            this.outputCB_ToAssemError.Location = new System.Drawing.Point(166, 120);
            this.outputCB_ToAssemError.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_ToAssemError.Name = "outputCB_ToAssemError";
            this.outputCB_ToAssemError.OutputCheckBoxOffText = "OFF";
            this.outputCB_ToAssemError.OutputCheckBoxOnText = "ON";
            this.outputCB_ToAssemError.OutputCheckBoxText = "對組裝機錯誤";
            this.outputCB_ToAssemError.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_ToAssemError.Size = new System.Drawing.Size(150, 30);
            this.outputCB_ToAssemError.TabIndex = 42;
            // 
            // outputCB_ToAssemSafe
            // 
            this.outputCB_ToAssemSafe.Location = new System.Drawing.Point(166, 86);
            this.outputCB_ToAssemSafe.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_ToAssemSafe.Name = "outputCB_ToAssemSafe";
            this.outputCB_ToAssemSafe.OutputCheckBoxOffText = "OFF";
            this.outputCB_ToAssemSafe.OutputCheckBoxOnText = "ON";
            this.outputCB_ToAssemSafe.OutputCheckBoxText = "對組裝機安全";
            this.outputCB_ToAssemSafe.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_ToAssemSafe.Size = new System.Drawing.Size(150, 30);
            this.outputCB_ToAssemSafe.TabIndex = 41;
            // 
            // outputCB_ToAssemHandshake
            // 
            this.outputCB_ToAssemHandshake.Location = new System.Drawing.Point(166, 52);
            this.outputCB_ToAssemHandshake.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_ToAssemHandshake.Name = "outputCB_ToAssemHandshake";
            this.outputCB_ToAssemHandshake.OutputCheckBoxOffText = "OFF";
            this.outputCB_ToAssemHandshake.OutputCheckBoxOnText = "ON";
            this.outputCB_ToAssemHandshake.OutputCheckBoxText = "對組裝機交握";
            this.outputCB_ToAssemHandshake.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_ToAssemHandshake.Size = new System.Drawing.Size(150, 30);
            this.outputCB_ToAssemHandshake.TabIndex = 40;
            // 
            // outputCB_ToAssemConn
            // 
            this.outputCB_ToAssemConn.Location = new System.Drawing.Point(166, 18);
            this.outputCB_ToAssemConn.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_ToAssemConn.Name = "outputCB_ToAssemConn";
            this.outputCB_ToAssemConn.OutputCheckBoxOffText = "OFF";
            this.outputCB_ToAssemConn.OutputCheckBoxOnText = "ON";
            this.outputCB_ToAssemConn.OutputCheckBoxText = "對組裝機連線";
            this.outputCB_ToAssemConn.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_ToAssemConn.Size = new System.Drawing.Size(150, 30);
            this.outputCB_ToAssemConn.TabIndex = 39;
            // 
            // grpBoxScrew
            // 
            this.grpBoxScrew.Controls.Add(this.outputCB_ScrewParam3);
            this.grpBoxScrew.Controls.Add(this.outputCB_ResetScrew);
            this.grpBoxScrew.Controls.Add(this.outputCB_ScrewParam2);
            this.grpBoxScrew.Controls.Add(this.outputCB_SetScrewInverse);
            this.grpBoxScrew.Controls.Add(this.outputCB_ScrewParam1);
            this.grpBoxScrew.Controls.Add(this.outputCB_SetScrewStart);
            this.grpBoxScrew.Controls.Add(this.outputCB_KeepScrewSignal);
            this.grpBoxScrew.Controls.Add(this.inputLB_ScrewTorque);
            this.grpBoxScrew.Controls.Add(this.nozzleCTRL_ScrewNozzle_2In2Out_Nozzle);
            this.grpBoxScrew.Controls.Add(this.inputLB_ScrewFinish);
            this.grpBoxScrew.Controls.Add(this.inputLB_ScrewReady);
            this.grpBoxScrew.Controls.Add(this.inputLB_ScrewStart);
            this.grpBoxScrew.Controls.Add(this.inputLB_ScrewError);
            this.grpBoxScrew.Controls.Add(this.inputLB_ScrewInverse);
            this.grpBoxScrew.Controls.Add(this.inputLB_ScrewDataFinish);
            this.grpBoxScrew.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxScrew.Location = new System.Drawing.Point(343, 172);
            this.grpBoxScrew.Name = "grpBoxScrew";
            this.grpBoxScrew.Padding = new System.Windows.Forms.Padding(0);
            this.grpBoxScrew.Size = new System.Drawing.Size(323, 328);
            this.grpBoxScrew.TabIndex = 36;
            this.grpBoxScrew.TabStop = false;
            this.grpBoxScrew.Text = "Screw";
            // 
            // outputCB_ScrewParam3
            // 
            this.outputCB_ScrewParam3.Location = new System.Drawing.Point(166, 86);
            this.outputCB_ScrewParam3.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_ScrewParam3.Name = "outputCB_ScrewParam3";
            this.outputCB_ScrewParam3.OutputCheckBoxOffText = "OFF";
            this.outputCB_ScrewParam3.OutputCheckBoxOnText = "ON";
            this.outputCB_ScrewParam3.OutputCheckBoxText = "起子參數3";
            this.outputCB_ScrewParam3.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_ScrewParam3.Size = new System.Drawing.Size(150, 30);
            this.outputCB_ScrewParam3.TabIndex = 34;
            // 
            // outputCB_ResetScrew
            // 
            this.outputCB_ResetScrew.Location = new System.Drawing.Point(166, 223);
            this.outputCB_ResetScrew.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_ResetScrew.Name = "outputCB_ResetScrew";
            this.outputCB_ResetScrew.OutputCheckBoxOffText = "OFF";
            this.outputCB_ResetScrew.OutputCheckBoxOnText = "ON";
            this.outputCB_ResetScrew.OutputCheckBoxText = "重置起子";
            this.outputCB_ResetScrew.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_ResetScrew.Size = new System.Drawing.Size(150, 30);
            this.outputCB_ResetScrew.TabIndex = 33;
            // 
            // outputCB_ScrewParam2
            // 
            this.outputCB_ScrewParam2.Location = new System.Drawing.Point(166, 52);
            this.outputCB_ScrewParam2.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_ScrewParam2.Name = "outputCB_ScrewParam2";
            this.outputCB_ScrewParam2.OutputCheckBoxOffText = "OFF";
            this.outputCB_ScrewParam2.OutputCheckBoxOnText = "ON";
            this.outputCB_ScrewParam2.OutputCheckBoxText = "起子參數2";
            this.outputCB_ScrewParam2.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_ScrewParam2.Size = new System.Drawing.Size(150, 30);
            this.outputCB_ScrewParam2.TabIndex = 32;
            // 
            // outputCB_SetScrewInverse
            // 
            this.outputCB_SetScrewInverse.Location = new System.Drawing.Point(166, 155);
            this.outputCB_SetScrewInverse.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_SetScrewInverse.Name = "outputCB_SetScrewInverse";
            this.outputCB_SetScrewInverse.OutputCheckBoxOffText = "OFF";
            this.outputCB_SetScrewInverse.OutputCheckBoxOnText = "ON";
            this.outputCB_SetScrewInverse.OutputCheckBoxText = "起子反轉";
            this.outputCB_SetScrewInverse.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_SetScrewInverse.Size = new System.Drawing.Size(150, 30);
            this.outputCB_SetScrewInverse.TabIndex = 31;
            // 
            // outputCB_ScrewParam1
            // 
            this.outputCB_ScrewParam1.Location = new System.Drawing.Point(166, 18);
            this.outputCB_ScrewParam1.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_ScrewParam1.Name = "outputCB_ScrewParam1";
            this.outputCB_ScrewParam1.OutputCheckBoxOffText = "OFF";
            this.outputCB_ScrewParam1.OutputCheckBoxOnText = "ON";
            this.outputCB_ScrewParam1.OutputCheckBoxText = "起子參數1";
            this.outputCB_ScrewParam1.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_ScrewParam1.Size = new System.Drawing.Size(150, 30);
            this.outputCB_ScrewParam1.TabIndex = 30;
            // 
            // outputCB_SetScrewStart
            // 
            this.outputCB_SetScrewStart.Location = new System.Drawing.Point(166, 121);
            this.outputCB_SetScrewStart.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_SetScrewStart.Name = "outputCB_SetScrewStart";
            this.outputCB_SetScrewStart.OutputCheckBoxOffText = "OFF";
            this.outputCB_SetScrewStart.OutputCheckBoxOnText = "ON";
            this.outputCB_SetScrewStart.OutputCheckBoxText = "起子啟動";
            this.outputCB_SetScrewStart.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_SetScrewStart.Size = new System.Drawing.Size(150, 30);
            this.outputCB_SetScrewStart.TabIndex = 29;
            // 
            // outputCB_KeepScrewSignal
            // 
            this.outputCB_KeepScrewSignal.Location = new System.Drawing.Point(166, 189);
            this.outputCB_KeepScrewSignal.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_KeepScrewSignal.Name = "outputCB_KeepScrewSignal";
            this.outputCB_KeepScrewSignal.OutputCheckBoxOffText = "OFF";
            this.outputCB_KeepScrewSignal.OutputCheckBoxOnText = "ON";
            this.outputCB_KeepScrewSignal.OutputCheckBoxText = "保持起子鎖附訊號";
            this.outputCB_KeepScrewSignal.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_KeepScrewSignal.Size = new System.Drawing.Size(150, 30);
            this.outputCB_KeepScrewSignal.TabIndex = 28;
            // 
            // cylinderCTRL_Feeder1_2In2Out_Cylinder
            // 
            this.cylinderCTRL_Feeder1_2In2Out_Cylinder.CheckBoxInText = "In";
            this.cylinderCTRL_Feeder1_2In2Out_Cylinder.CheckBoxOutText = "Out";
            this.cylinderCTRL_Feeder1_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_Feeder1_2In2Out_Cylinder.CylinderDisplayText = "供料機1號汽缸";
            this.cylinderCTRL_Feeder1_2In2Out_Cylinder.Location = new System.Drawing.Point(12, 52);
            this.cylinderCTRL_Feeder1_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_Feeder1_2In2Out_Cylinder.Name = "cylinderCTRL_Feeder1_2In2Out_Cylinder";
            this.cylinderCTRL_Feeder1_2In2Out_Cylinder.Size = new System.Drawing.Size(150, 64);
            this.cylinderCTRL_Feeder1_2In2Out_Cylinder.TabIndex = 37;
            // 
            // cylinderCTRL_Feeder2_2In2Out_Cylinder
            // 
            this.cylinderCTRL_Feeder2_2In2Out_Cylinder.CheckBoxInText = "In";
            this.cylinderCTRL_Feeder2_2In2Out_Cylinder.CheckBoxOutText = "Out";
            this.cylinderCTRL_Feeder2_2In2Out_Cylinder.CheckBoxReleaseText = "Release";
            this.cylinderCTRL_Feeder2_2In2Out_Cylinder.CylinderDisplayText = "供料機2號汽缸";
            this.cylinderCTRL_Feeder2_2In2Out_Cylinder.Location = new System.Drawing.Point(166, 51);
            this.cylinderCTRL_Feeder2_2In2Out_Cylinder.Margin = new System.Windows.Forms.Padding(2);
            this.cylinderCTRL_Feeder2_2In2Out_Cylinder.Name = "cylinderCTRL_Feeder2_2In2Out_Cylinder";
            this.cylinderCTRL_Feeder2_2In2Out_Cylinder.Size = new System.Drawing.Size(150, 64);
            this.cylinderCTRL_Feeder2_2In2Out_Cylinder.TabIndex = 38;
            // 
            // grpBoxFeeder
            // 
            this.grpBoxFeeder.Controls.Add(this.inputLB_Feeder1);
            this.grpBoxFeeder.Controls.Add(this.cylinderCTRL_Feeder2_2In2Out_Cylinder);
            this.grpBoxFeeder.Controls.Add(this.inputLB_Feeder2);
            this.grpBoxFeeder.Controls.Add(this.cylinderCTRL_Feeder1_2In2Out_Cylinder);
            this.grpBoxFeeder.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxFeeder.Location = new System.Drawing.Point(16, 343);
            this.grpBoxFeeder.Name = "grpBoxFeeder";
            this.grpBoxFeeder.Padding = new System.Windows.Forms.Padding(0);
            this.grpBoxFeeder.Size = new System.Drawing.Size(322, 126);
            this.grpBoxFeeder.TabIndex = 39;
            this.grpBoxFeeder.TabStop = false;
            this.grpBoxFeeder.Text = "Screw Feeder";
            // 
            // grpBoxOthers
            // 
            this.grpBoxOthers.Controls.Add(this.outputCB_ChgHeadSignal2);
            this.grpBoxOthers.Controls.Add(this.outputCB_ChgHeadSignal1);
            this.grpBoxOthers.Controls.Add(this.inputLB_NoScrewInHand);
            this.grpBoxOthers.Controls.Add(this.inputLB_Shelf1);
            this.grpBoxOthers.Controls.Add(this.inputLB_Shelf2);
            this.grpBoxOthers.Controls.Add(this.inputLB_Shelf3);
            this.grpBoxOthers.Controls.Add(this.inputLB_Light_Gate_Safety);
            this.grpBoxOthers.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxOthers.Location = new System.Drawing.Point(672, 6);
            this.grpBoxOthers.Name = "grpBoxOthers";
            this.grpBoxOthers.Padding = new System.Windows.Forms.Padding(0);
            this.grpBoxOthers.Size = new System.Drawing.Size(168, 257);
            this.grpBoxOthers.TabIndex = 40;
            this.grpBoxOthers.TabStop = false;
            this.grpBoxOthers.Text = "Other IO";
            // 
            // outputCB_ChgHeadSignal2
            // 
            this.outputCB_ChgHeadSignal2.Location = new System.Drawing.Point(12, 222);
            this.outputCB_ChgHeadSignal2.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_ChgHeadSignal2.Name = "outputCB_ChgHeadSignal2";
            this.outputCB_ChgHeadSignal2.OutputCheckBoxOffText = "OFF";
            this.outputCB_ChgHeadSignal2.OutputCheckBoxOnText = "ON";
            this.outputCB_ChgHeadSignal2.OutputCheckBoxText = "快換頭訊號2";
            this.outputCB_ChgHeadSignal2.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_ChgHeadSignal2.Size = new System.Drawing.Size(150, 30);
            this.outputCB_ChgHeadSignal2.TabIndex = 34;
            // 
            // outputCB_ChgHeadSignal1
            // 
            this.outputCB_ChgHeadSignal1.Location = new System.Drawing.Point(12, 188);
            this.outputCB_ChgHeadSignal1.Margin = new System.Windows.Forms.Padding(2);
            this.outputCB_ChgHeadSignal1.Name = "outputCB_ChgHeadSignal1";
            this.outputCB_ChgHeadSignal1.OutputCheckBoxOffText = "OFF";
            this.outputCB_ChgHeadSignal1.OutputCheckBoxOnText = "ON";
            this.outputCB_ChgHeadSignal1.OutputCheckBoxText = "快換頭訊號1";
            this.outputCB_ChgHeadSignal1.OutputCheckBoxTextAlign = System.Drawing.ContentAlignment.MiddleCenter;
            this.outputCB_ChgHeadSignal1.Size = new System.Drawing.Size(150, 30);
            this.outputCB_ChgHeadSignal1.TabIndex = 33;
            // 
            // MessagePage
            // 
            this.MessagePage.Controls.Add(this.grpBoxPassSetting);
            this.MessagePage.Controls.Add(this.SFISMsg_groupBox);
            this.MessagePage.Controls.Add(this.grpBoxProductType);
            this.MessagePage.Location = new System.Drawing.Point(4, 25);
            this.MessagePage.Name = "MessagePage";
            this.MessagePage.Size = new System.Drawing.Size(937, 858);
            this.MessagePage.TabIndex = 7;
            this.MessagePage.Text = "Message";
            this.MessagePage.UseVisualStyleBackColor = true;
            // 
            // grpBoxPassSetting
            // 
            this.grpBoxPassSetting.Controls.Add(this.chbIsUploadSFIS);
            this.grpBoxPassSetting.Controls.Add(this.chbIsOmniverseEnabled);
            this.grpBoxPassSetting.Font = new System.Drawing.Font("微軟正黑體", 18F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxPassSetting.Location = new System.Drawing.Point(9, 13);
            this.grpBoxPassSetting.Name = "grpBoxPassSetting";
            this.grpBoxPassSetting.Padding = new System.Windows.Forms.Padding(0);
            this.grpBoxPassSetting.Size = new System.Drawing.Size(235, 190);
            this.grpBoxPassSetting.TabIndex = 17;
            this.grpBoxPassSetting.TabStop = false;
            this.grpBoxPassSetting.Text = "Pass Setting";
            // 
            // chbIsUploadSFIS
            // 
            this.chbIsUploadSFIS.AutoSize = true;
            this.chbIsUploadSFIS.Checked = true;
            this.chbIsUploadSFIS.CheckState = System.Windows.Forms.CheckState.Checked;
            this.chbIsUploadSFIS.Font = new System.Drawing.Font("微軟正黑體", 16F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel);
            this.chbIsUploadSFIS.Location = new System.Drawing.Point(6, 37);
            this.chbIsUploadSFIS.Name = "chbIsUploadSFIS";
            this.chbIsUploadSFIS.Size = new System.Drawing.Size(125, 25);
            this.chbIsUploadSFIS.TabIndex = 15;
            this.chbIsUploadSFIS.Text = "是否上傳SFIS";
            this.chbIsUploadSFIS.UseVisualStyleBackColor = true;
            this.chbIsUploadSFIS.CheckedChanged += new System.EventHandler(this.chbIsUploadSFIS_CheckedChanged);
            // 
            // chbIsOmniverseEnabled
            // 
            this.chbIsOmniverseEnabled.AutoSize = true;
            this.chbIsOmniverseEnabled.Checked = true;
            this.chbIsOmniverseEnabled.CheckState = System.Windows.Forms.CheckState.Checked;
            this.chbIsOmniverseEnabled.Font = new System.Drawing.Font("微軟正黑體", 16F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel);
            this.chbIsOmniverseEnabled.Location = new System.Drawing.Point(6, 68);
            this.chbIsOmniverseEnabled.Name = "chbIsOmniverseEnabled";
            this.chbIsOmniverseEnabled.Size = new System.Drawing.Size(210, 25);
            this.chbIsOmniverseEnabled.TabIndex = 16;
            this.chbIsOmniverseEnabled.Text = "是否詢問DigitalTwin機種";
            this.chbIsOmniverseEnabled.UseVisualStyleBackColor = true;
            this.chbIsOmniverseEnabled.CheckedChanged += new System.EventHandler(this.chbIsOmniverseEnabled_CheckedChanged);
            // 
            // SFISMsg_groupBox
            // 
            this.SFISMsg_groupBox.Controls.Add(this.tbSFISmsg);
            this.SFISMsg_groupBox.Font = new System.Drawing.Font("微軟正黑體", 18F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.SFISMsg_groupBox.Location = new System.Drawing.Point(9, 209);
            this.SFISMsg_groupBox.Name = "SFISMsg_groupBox";
            this.SFISMsg_groupBox.Padding = new System.Windows.Forms.Padding(0);
            this.SFISMsg_groupBox.Size = new System.Drawing.Size(504, 146);
            this.SFISMsg_groupBox.TabIndex = 16;
            this.SFISMsg_groupBox.TabStop = false;
            this.SFISMsg_groupBox.Text = "SFIS Message";
            // 
            // tbSFISmsg
            // 
            this.tbSFISmsg.DisplayField = null;
            this.tbSFISmsg.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.tbSFISmsg.Location = new System.Drawing.Point(6, 34);
            this.tbSFISmsg.Multiline = true;
            this.tbSFISmsg.Name = "tbSFISmsg";
            this.tbSFISmsg.RegExpress = null;
            this.tbSFISmsg.ScrollBars = System.Windows.Forms.ScrollBars.Both;
            this.tbSFISmsg.Size = new System.Drawing.Size(492, 98);
            this.tbSFISmsg.TabIndex = 2;
            this.tbSFISmsg.WatermarkText = null;
            // 
            // grpBoxProductType
            // 
            this.grpBoxProductType.Controls.Add(this.panelCurrent);
            this.grpBoxProductType.Controls.Add(this.panelColorBlock3);
            this.grpBoxProductType.Controls.Add(this.panelColorBlock2);
            this.grpBoxProductType.Controls.Add(this.panelColorBlock1);
            this.grpBoxProductType.Font = new System.Drawing.Font("微軟正黑體", 18F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxProductType.Location = new System.Drawing.Point(265, 13);
            this.grpBoxProductType.Name = "grpBoxProductType";
            this.grpBoxProductType.Padding = new System.Windows.Forms.Padding(0);
            this.grpBoxProductType.Size = new System.Drawing.Size(295, 190);
            this.grpBoxProductType.TabIndex = 15;
            this.grpBoxProductType.TabStop = false;
            this.grpBoxProductType.Text = "Product Type";
            // 
            // panelCurrent
            // 
            this.panelCurrent.Controls.Add(this.txtCurrentWorkType);
            this.panelCurrent.Controls.Add(this.lbCurrentWorkType);
            this.panelCurrent.Font = new System.Drawing.Font("新細明體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.panelCurrent.Location = new System.Drawing.Point(16, 35);
            this.panelCurrent.Name = "panelCurrent";
            this.panelCurrent.Padding = new System.Windows.Forms.Padding(3);
            this.panelCurrent.Size = new System.Drawing.Size(257, 27);
            this.panelCurrent.TabIndex = 8;
            // 
            // txtCurrentWorkType
            // 
            this.txtCurrentWorkType.AuthorityLevel = MtdLibrary.Data.EditAuthorityLevel.Disable;
            this.txtCurrentWorkType.BackColor = System.Drawing.SystemColors.Window;
            this.txtCurrentWorkType.BorderStyle = System.Windows.Forms.BorderStyle.None;
            this.txtCurrentWorkType.DisplayField = null;
            this.txtCurrentWorkType.Dock = System.Windows.Forms.DockStyle.Left;
            this.txtCurrentWorkType.Font = new System.Drawing.Font("微軟正黑體", 16F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel);
            this.txtCurrentWorkType.Location = new System.Drawing.Point(113, 3);
            this.txtCurrentWorkType.Name = "txtCurrentWorkType";
            this.txtCurrentWorkType.ReadOnly = true;
            this.txtCurrentWorkType.RegExpress = null;
            this.txtCurrentWorkType.Size = new System.Drawing.Size(100, 22);
            this.txtCurrentWorkType.TabIndex = 8;
            this.txtCurrentWorkType.WatermarkText = null;
            // 
            // lbCurrentWorkType
            // 
            this.lbCurrentWorkType.AutoSize = true;
            this.lbCurrentWorkType.Dock = System.Windows.Forms.DockStyle.Left;
            this.lbCurrentWorkType.Font = new System.Drawing.Font("微軟正黑體", 16F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel);
            this.lbCurrentWorkType.Location = new System.Drawing.Point(3, 3);
            this.lbCurrentWorkType.Name = "lbCurrentWorkType";
            this.lbCurrentWorkType.Size = new System.Drawing.Size(110, 21);
            this.lbCurrentWorkType.TabIndex = 6;
            this.lbCurrentWorkType.Text = "當前作業機種:";
            this.lbCurrentWorkType.TextAlign = System.Drawing.ContentAlignment.MiddleLeft;
            // 
            // panelColorBlock3
            // 
            this.panelColorBlock3.BackColor = System.Drawing.Color.FromArgb(((int)(((byte)(128)))), ((int)(((byte)(255)))), ((int)(((byte)(128)))));
            this.panelColorBlock3.Controls.Add(this.txtSfisChoose);
            this.panelColorBlock3.Controls.Add(this.lbSfisChoose);
            this.panelColorBlock3.Font = new System.Drawing.Font("新細明體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.panelColorBlock3.Location = new System.Drawing.Point(16, 143);
            this.panelColorBlock3.Name = "panelColorBlock3";
            this.panelColorBlock3.Padding = new System.Windows.Forms.Padding(3);
            this.panelColorBlock3.Size = new System.Drawing.Size(257, 25);
            this.panelColorBlock3.TabIndex = 5;
            // 
            // txtSfisChoose
            // 
            this.txtSfisChoose.AuthorityLevel = MtdLibrary.Data.EditAuthorityLevel.Disable;
            this.txtSfisChoose.BackColor = System.Drawing.Color.FromArgb(((int)(((byte)(128)))), ((int)(((byte)(255)))), ((int)(((byte)(128)))));
            this.txtSfisChoose.BorderStyle = System.Windows.Forms.BorderStyle.None;
            this.txtSfisChoose.DisplayField = null;
            this.txtSfisChoose.Dock = System.Windows.Forms.DockStyle.Left;
            this.txtSfisChoose.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel);
            this.txtSfisChoose.Location = new System.Drawing.Point(71, 3);
            this.txtSfisChoose.Name = "txtSfisChoose";
            this.txtSfisChoose.ReadOnly = true;
            this.txtSfisChoose.RegExpress = null;
            this.txtSfisChoose.Size = new System.Drawing.Size(100, 19);
            this.txtSfisChoose.TabIndex = 6;
            this.txtSfisChoose.WatermarkText = null;
            // 
            // lbSfisChoose
            // 
            this.lbSfisChoose.AutoSize = true;
            this.lbSfisChoose.BackColor = System.Drawing.Color.Transparent;
            this.lbSfisChoose.Dock = System.Windows.Forms.DockStyle.Left;
            this.lbSfisChoose.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.lbSfisChoose.Location = new System.Drawing.Point(3, 3);
            this.lbSfisChoose.Margin = new System.Windows.Forms.Padding(0);
            this.lbSfisChoose.Name = "lbSfisChoose";
            this.lbSfisChoose.Size = new System.Drawing.Size(68, 18);
            this.lbSfisChoose.TabIndex = 5;
            this.lbSfisChoose.Text = "SFIS機種:";
            this.lbSfisChoose.TextAlign = System.Drawing.ContentAlignment.MiddleLeft;
            // 
            // panelColorBlock2
            // 
            this.panelColorBlock2.BackColor = System.Drawing.Color.LightSalmon;
            this.panelColorBlock2.Controls.Add(this.txtOmniverseChoose);
            this.panelColorBlock2.Controls.Add(this.lbOmniverseChoose);
            this.panelColorBlock2.Font = new System.Drawing.Font("新細明體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.panelColorBlock2.Location = new System.Drawing.Point(16, 112);
            this.panelColorBlock2.Name = "panelColorBlock2";
            this.panelColorBlock2.Padding = new System.Windows.Forms.Padding(3);
            this.panelColorBlock2.Size = new System.Drawing.Size(257, 25);
            this.panelColorBlock2.TabIndex = 4;
            // 
            // txtOmniverseChoose
            // 
            this.txtOmniverseChoose.AuthorityLevel = MtdLibrary.Data.EditAuthorityLevel.Disable;
            this.txtOmniverseChoose.BackColor = System.Drawing.Color.LightSalmon;
            this.txtOmniverseChoose.BorderStyle = System.Windows.Forms.BorderStyle.None;
            this.txtOmniverseChoose.DisplayField = null;
            this.txtOmniverseChoose.Dock = System.Windows.Forms.DockStyle.Left;
            this.txtOmniverseChoose.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel);
            this.txtOmniverseChoose.Location = new System.Drawing.Point(117, 3);
            this.txtOmniverseChoose.Name = "txtOmniverseChoose";
            this.txtOmniverseChoose.ReadOnly = true;
            this.txtOmniverseChoose.RegExpress = null;
            this.txtOmniverseChoose.Size = new System.Drawing.Size(100, 19);
            this.txtOmniverseChoose.TabIndex = 5;
            this.txtOmniverseChoose.WatermarkText = null;
            // 
            // lbOmniverseChoose
            // 
            this.lbOmniverseChoose.AutoSize = true;
            this.lbOmniverseChoose.BackColor = System.Drawing.Color.Transparent;
            this.lbOmniverseChoose.Dock = System.Windows.Forms.DockStyle.Left;
            this.lbOmniverseChoose.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.lbOmniverseChoose.Location = new System.Drawing.Point(3, 3);
            this.lbOmniverseChoose.Margin = new System.Windows.Forms.Padding(0);
            this.lbOmniverseChoose.Name = "lbOmniverseChoose";
            this.lbOmniverseChoose.Size = new System.Drawing.Size(114, 18);
            this.lbOmniverseChoose.TabIndex = 4;
            this.lbOmniverseChoose.Text = "Omniverse機種:";
            this.lbOmniverseChoose.TextAlign = System.Drawing.ContentAlignment.MiddleLeft;
            // 
            // panelColorBlock1
            // 
            this.panelColorBlock1.BackColor = System.Drawing.SystemColors.InactiveCaption;
            this.panelColorBlock1.Controls.Add(this.txtManualChoose);
            this.panelColorBlock1.Controls.Add(this.lbManualChoose);
            this.panelColorBlock1.Font = new System.Drawing.Font("新細明體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.panelColorBlock1.ForeColor = System.Drawing.SystemColors.InactiveCaptionText;
            this.panelColorBlock1.Location = new System.Drawing.Point(16, 81);
            this.panelColorBlock1.Name = "panelColorBlock1";
            this.panelColorBlock1.Padding = new System.Windows.Forms.Padding(3);
            this.panelColorBlock1.Size = new System.Drawing.Size(257, 25);
            this.panelColorBlock1.TabIndex = 1;
            // 
            // txtManualChoose
            // 
            this.txtManualChoose.AuthorityLevel = MtdLibrary.Data.EditAuthorityLevel.Disable;
            this.txtManualChoose.BackColor = System.Drawing.SystemColors.InactiveCaption;
            this.txtManualChoose.BorderStyle = System.Windows.Forms.BorderStyle.None;
            this.txtManualChoose.DisplayField = null;
            this.txtManualChoose.Dock = System.Windows.Forms.DockStyle.Left;
            this.txtManualChoose.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel);
            this.txtManualChoose.Location = new System.Drawing.Point(71, 3);
            this.txtManualChoose.Name = "txtManualChoose";
            this.txtManualChoose.ReadOnly = true;
            this.txtManualChoose.RegExpress = null;
            this.txtManualChoose.Size = new System.Drawing.Size(100, 19);
            this.txtManualChoose.TabIndex = 4;
            this.txtManualChoose.WatermarkText = null;
            // 
            // lbManualChoose
            // 
            this.lbManualChoose.AutoSize = true;
            this.lbManualChoose.BackColor = System.Drawing.Color.Transparent;
            this.lbManualChoose.Dock = System.Windows.Forms.DockStyle.Left;
            this.lbManualChoose.Font = new System.Drawing.Font("微軟正黑體", 14F, System.Drawing.FontStyle.Bold, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.lbManualChoose.Location = new System.Drawing.Point(3, 3);
            this.lbManualChoose.Margin = new System.Windows.Forms.Padding(0);
            this.lbManualChoose.Name = "lbManualChoose";
            this.lbManualChoose.Size = new System.Drawing.Size(68, 18);
            this.lbManualChoose.TabIndex = 3;
            this.lbManualChoose.Text = "人員選擇:";
            this.lbManualChoose.TextAlign = System.Drawing.ContentAlignment.MiddleLeft;
            // 
            // screwReaderPage
            // 
            this.screwReaderPage.Controls.Add(this.panelPlot);
            this.screwReaderPage.Location = new System.Drawing.Point(4, 25);
            this.screwReaderPage.Name = "screwReaderPage";
            this.screwReaderPage.Padding = new System.Windows.Forms.Padding(10, 5, 0, 0);
            this.screwReaderPage.Size = new System.Drawing.Size(937, 858);
            this.screwReaderPage.TabIndex = 8;
            this.screwReaderPage.Text = "ScrewReader";
            this.screwReaderPage.UseVisualStyleBackColor = true;
            // 
            // panelPlot
            // 
            this.panelPlot.Controls.Add(this.screwReader);
            this.panelPlot.Dock = System.Windows.Forms.DockStyle.Top;
            this.panelPlot.Font = new System.Drawing.Font("新細明體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.panelPlot.Location = new System.Drawing.Point(10, 5);
            this.panelPlot.Name = "panelPlot";
            this.panelPlot.Size = new System.Drawing.Size(927, 574);
            this.panelPlot.TabIndex = 1;
            // 
            // grpBoxScrewResultData
            // 
            this.grpBoxScrewResultData.Controls.Add(this.panelScrewResult);
            this.grpBoxScrewResultData.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.grpBoxScrewResultData.Location = new System.Drawing.Point(344, 506);
            this.grpBoxScrewResultData.Name = "grpBoxScrewResultData";
            this.grpBoxScrewResultData.Padding = new System.Windows.Forms.Padding(0, 10, 0, 0);
            this.grpBoxScrewResultData.Size = new System.Drawing.Size(497, 283);
            this.grpBoxScrewResultData.TabIndex = 43;
            this.grpBoxScrewResultData.TabStop = false;
            this.grpBoxScrewResultData.Text = "Screw Result";
            // 
            // panelScrewResult
            // 
            this.panelScrewResult.AutoScroll = true;
            this.panelScrewResult.Controls.Add(this.gridScrewResult);
            this.panelScrewResult.Dock = System.Windows.Forms.DockStyle.Fill;
            this.panelScrewResult.Font = new System.Drawing.Font("新細明體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.panelScrewResult.Location = new System.Drawing.Point(0, 26);
            this.panelScrewResult.Name = "panelScrewResult";
            this.panelScrewResult.Size = new System.Drawing.Size(497, 257);
            this.panelScrewResult.TabIndex = 41;
            // 
            // gridScrewResult
            // 
            this.gridScrewResult.AllowDrop = true;
            this.gridScrewResult.AutoSizeColumnsMode = System.Windows.Forms.DataGridViewAutoSizeColumnsMode.Fill;
            this.gridScrewResult.ColumnHeadersHeightSizeMode = System.Windows.Forms.DataGridViewColumnHeadersHeightSizeMode.AutoSize;
            this.gridScrewResult.Dock = System.Windows.Forms.DockStyle.Fill;
            this.gridScrewResult.Location = new System.Drawing.Point(0, 0);
            this.gridScrewResult.Name = "gridScrewResult";
            this.gridScrewResult.RowTemplate.Height = 24;
            this.gridScrewResult.ShowRowNumber = false;
            this.gridScrewResult.Size = new System.Drawing.Size(497, 257);
            this.gridScrewResult.TabIndex = 0;
            // 
            // btnReloadScrewInfo
            // 
            this.btnReloadScrewInfo.FlatStyle = System.Windows.Forms.FlatStyle.Popup;
            this.btnReloadScrewInfo.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.btnReloadScrewInfo.Location = new System.Drawing.Point(673, 476);
            this.btnReloadScrewInfo.Name = "btnReloadScrewInfo";
            this.btnReloadScrewInfo.Size = new System.Drawing.Size(141, 23);
            this.btnReloadScrewInfo.TabIndex = 44;
            this.btnReloadScrewInfo.Text = "Reload ScrewInfo";
            this.btnReloadScrewInfo.UseVisualStyleBackColor = true;
            this.btnReloadScrewInfo.Click += new System.EventHandler(this.btnReloadScrewInfo_Click);
            // 
            // imgProcManagerCtrl
            // 
            this.imgProcManagerCtrl.Location = new System.Drawing.Point(468, 37);
            this.imgProcManagerCtrl.Margin = new System.Windows.Forms.Padding(3, 4, 3, 4);
            this.imgProcManagerCtrl.Name = "imgProcManagerCtrl";
            this.imgProcManagerCtrl.Size = new System.Drawing.Size(458, 740);
            this.imgProcManagerCtrl.TabIndex = 4;
            // 
            // screwReader
            // 
            this.screwReader.Dock = System.Windows.Forms.DockStyle.Fill;
            this.screwReader.Font = new System.Drawing.Font("微軟正黑體", 12F, System.Drawing.FontStyle.Regular, System.Drawing.GraphicsUnit.Pixel, ((byte)(136)));
            this.screwReader.Location = new System.Drawing.Point(0, 0);
            this.screwReader.Margin = new System.Windows.Forms.Padding(0);
            this.screwReader.Name = "screwReader";
            this.screwReader.Padding = new System.Windows.Forms.Padding(5, 0, 5, 0);
            this.screwReader.ScrewReaderName = "";
            this.screwReader.Size = new System.Drawing.Size(927, 574);
            this.screwReader.TabIndex = 0;
            // 
            // button1
            // 
            this.button1.Location = new System.Drawing.Point(696, 35);
            this.button1.Name = "button1";
            this.button1.Size = new System.Drawing.Size(75, 23);
            this.button1.TabIndex = 2;
            this.button1.Text = "button1";
            this.button1.UseVisualStyleBackColor = true;
            this.button1.Click += new System.EventHandler(this.button1_Click);
            // 
            // ScrewForm
            // 
            this.AutoScaleDimensions = new System.Drawing.SizeF(7F, 16F);
            this.AutoScaleMode = System.Windows.Forms.AutoScaleMode.Font;
            this.ClientSize = new System.Drawing.Size(945, 911);
            this.Name = "ScrewForm";
            this.Text = "ScrewForm";
            this.Load += new System.EventHandler(this.ScrewForm_Load);
            this.tabControl.ResumeLayout(false);
            this.dioPage.ResumeLayout(false);
            this.robotPage.ResumeLayout(false);
            this.cameraAndImgProcPage.ResumeLayout(false);
            this.alignmentPage.ResumeLayout(false);
            this.stepTestPage.ResumeLayout(false);
            this.panelTest.ResumeLayout(false);
            this.grpBoxScrewPosCal.ResumeLayout(false);
            this.grpBoxScrewSignal.ResumeLayout(false);
            this.grpBoxScrewResult.ResumeLayout(false);
            this.grpBoxScrewProc.ResumeLayout(false);
            this.grpBoxChkAssemHndshk.ResumeLayout(false);
            this.grpBoxChkAssemConn.ResumeLayout(false);
            this.grpBoxBasic.ResumeLayout(false);
            this.grpBoxPhyButton.ResumeLayout(false);
            this.grpBoxAssemComm.ResumeLayout(false);
            this.grpBoxScrew.ResumeLayout(false);
            this.grpBoxFeeder.ResumeLayout(false);
            this.grpBoxOthers.ResumeLayout(false);
            this.MessagePage.ResumeLayout(false);
            this.grpBoxPassSetting.ResumeLayout(false);
            this.grpBoxPassSetting.PerformLayout();
            this.SFISMsg_groupBox.ResumeLayout(false);
            this.SFISMsg_groupBox.PerformLayout();
            this.grpBoxProductType.ResumeLayout(false);
            this.panelCurrent.ResumeLayout(false);
            this.panelCurrent.PerformLayout();
            this.panelColorBlock3.ResumeLayout(false);
            this.panelColorBlock3.PerformLayout();
            this.panelColorBlock2.ResumeLayout(false);
            this.panelColorBlock2.PerformLayout();
            this.panelColorBlock1.ResumeLayout(false);
            this.panelColorBlock1.PerformLayout();
            this.screwReaderPage.ResumeLayout(false);
            this.panelPlot.ResumeLayout(false);
            this.grpBoxScrewResultData.ResumeLayout(false);
            this.panelScrewResult.ResumeLayout(false);
            ((System.ComponentModel.ISupportInitialize)(this.gridScrewResult)).EndInit();
            this.ResumeLayout(false);
            this.PerformLayout();

        }

        #endregion
        private System.Windows.Forms.Panel panelTest;
        private MtdViewGroupBox grpBoxScrewPosCal;
        private MtdViewGroupBox grpBoxScrewSignal;
        private MtdViewGroupBox grpBoxScrewResult;
        private MtdViewGroupBox grpBoxScrewProc;
        private MtdViewGroupBox grpBoxChkAssemHndshk;
        private MtdViewGroupBox grpBoxChkAssemConn;
        internal ThreadStepRunUI threadSRUI_ScrewPosCal;
        internal ThreadStepRunUI threadSRUI_ScrewSignal;
        internal ThreadStepRunUI threadSRUI_ScrewResult;
        internal ThreadStepRunUI threadSRUI_Screw;
        internal ThreadStepRunUI threadSRUI_ChkAssemHndshk;
        internal ThreadStepRunUI threadSRUI_ChkAssemConn;
        private RobotUiLibrary.RobotUiControl robotUiControl_EpsonRobot;
        private IoControl.OutputButton outputBTN_Safety_Buzzer;
        private IoControl.OutputCheckBox outputCB_Safety_RedLight;
        private IoControl.OutputCheckBox outputCB_Safety_YellowLight;
        private IoControl.OutputCheckBox outputCB_Safety_GreenLight;
        private IoControl.InputLabel inputLB_ResetPhyButton;
        private IoControl.InputLabel inputLB_PausePhyButton;
        private IoControl.InputLabel inputLB_StopPhyButton;
        private IoControl.InputLabel inputLB_StartPhyButton;
        private IoControl.InputLabel inputLB_Safety_EmergencyStop;
        private IoControl.InputLabel inputLB_Safety_DoorSensor;
        private IoControl.OutputCheckBox outputCB_ResetPhyButtonLamp;
        private IoControl.OutputCheckBox outputCB_PausePhyButtonLamp;
        private IoControl.OutputCheckBox outputCB_StopPhyButtonLamp;
        private IoControl.OutputCheckBox outputCB_StartPhyButtonLamp;
        private IoControl.InputLabel inputLB_Light_Gate_Safety;
        private IoControl.InputLabel inputLB_Shelf3;
        private IoControl.InputLabel inputLB_Shelf2;
        private IoControl.InputLabel inputLB_Shelf1;
        private IoControl.InputLabel inputLB_NoScrewInHand;
        private IoControl.InputLabel inputLB_ScrewDataFinish;
        private IoControl.InputLabel inputLB_ScrewInverse;
        private IoControl.InputLabel inputLB_ScrewError;
        private IoControl.InputLabel inputLB_ScrewStart;
        private IoControl.InputLabel inputLB_ScrewReady;
        private IoControl.InputLabel inputLB_ScrewFinish;
        private IoControl.InputLabel inputLB_ScrewTorque;
        private IoControl.InputLabel inputLB_Feeder2;
        private IoControl.InputLabel inputLB_Feeder1;
        private IoControl.InputLabel inputLB_AssemError;
        private IoControl.InputLabel inputLB_AssemSafe;
        private IoControl.InputLabel inputLB_AssemHandshake;
        private MtdComponent.NozzleControl nozzleCTRL_ScrewNozzle_2In2Out_Nozzle;
        private IoControl.InputLabel inputLB_AssemConnect;
        private MtdViewGroupBox grpBoxBasic;
        private MtdComponent.PressureSensorLabel pressureSensorLB_Safety_Total_2In_PressureSensor;
        private MtdViewGroupBox grpBoxScrew;
        private MtdViewGroupBox grpBoxAssemComm;
        private MtdViewGroupBox grpBoxPhyButton;
        private IoControl.OutputCheckBox outputCB_ScrewParam2;
        private IoControl.OutputCheckBox outputCB_SetScrewInverse;
        private IoControl.OutputCheckBox outputCB_ScrewParam1;
        private IoControl.OutputCheckBox outputCB_SetScrewStart;
        private IoControl.OutputCheckBox outputCB_KeepScrewSignal;
        private MtdComponent.CylinderControl cylinderCTRL_Feeder2_2In2Out_Cylinder;
        private MtdComponent.CylinderControl cylinderCTRL_Feeder1_2In2Out_Cylinder;
        private IoControl.OutputCheckBox outputCB_ToAssemError;
        private IoControl.OutputCheckBox outputCB_ToAssemSafe;
        private IoControl.OutputCheckBox outputCB_ToAssemHandshake;
        private IoControl.OutputCheckBox outputCB_ToAssemConn;
        private MtdViewGroupBox grpBoxOthers;
        private MtdViewGroupBox grpBoxFeeder;
        private MtdViewTabControl tcCCDDisplaySelect;
        internal RobotUiLibrary.RobotPositionTunerUI robotPosTuner;
        internal System.Windows.Forms.TabPage robotPage;
        internal System.Windows.Forms.TabPage cameraAndImgProcPage;
        internal System.Windows.Forms.TabPage barcodePage;
        internal System.Windows.Forms.TabPage alignmentPage;
        internal System.Windows.Forms.TabPage stepTestPage;
        internal MtdVisionAlignment.EyeInHandUI eyeInHandUI;
        private System.Windows.Forms.TabPage MessagePage;
        private MtdViewGroupBox grpBoxPassSetting;
        private MtdViewCheckBox chbIsUploadSFIS;
        private MtdViewCheckBox chbIsOmniverseEnabled;
        private MtdViewGroupBox SFISMsg_groupBox;
        private MtdViewTextBox tbSFISmsg;
        private MtdViewGroupBox grpBoxProductType;
        private MtdViewPanel panelColorBlock3;
        private MtdViewPanel panelColorBlock2;
        private MtdViewPanel panelColorBlock1;
        internal MtdViewLabel lbCurrentWorkType;
        internal MtdViewLabel lbSfisChoose;
        internal MtdViewLabel lbOmniverseChoose;
        internal MtdViewLabel lbManualChoose;
        private MtdViewTextBox txtSfisChoose;
        private MtdViewTextBox txtOmniverseChoose;
        private MtdViewTextBox txtManualChoose;
        private MtdViewPanel panelCurrent;
        private MtdViewTextBox txtCurrentWorkType;
        private IoControl.OutputCheckBox outputCB_ChgHeadSignal2;
        private IoControl.OutputCheckBox outputCB_ChgHeadSignal1;
        private IoControl.OutputCheckBox outputCB_ResetScrew;
        private System.Windows.Forms.TabPage screwReaderPage;
        private ScrewControllerWithScottPlot screwReader;
        private MtdViewLabel lblVisionReceipe;
        private MtdViewComboBox cmbVisionReceipe;
        private ImgProcUserInterface.ImgprocManagerUserControl imgProcManagerCtrl;
        private MtdComponent.ThreadCommunicationControl threadCommChkAssemHandshake;
        private MtdComponent.ThreadCommunicationControl threadCommChkAssemConn;
        private MtdViewPanel panelPlot;
        private MtdViewButton mtdViewButton1;
        private IoControl.OutputCheckBox outputCB_ScrewParam3;
        private MtdViewGroupBox grpBoxScrewResultData;
        private MtdViewPanel panelScrewResult;
        private MtdViewDataGridview gridScrewResult;
        private MtdViewButton btnReloadScrewInfo;
        private System.Windows.Forms.Button button1;
    }
}

```

以下是`IOTable.csv`內的資料:

|
