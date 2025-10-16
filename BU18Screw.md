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
            
            //中略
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

|Key|CardIndex|DI(I)/DO(O)|Port|Bit|TypeData|
|---|---------|-----------|----|----|-------|
Safety_EmergencyStop | 0 | I | 0 | 0 | inputLB_
Safety_DoorSensor | 0 | I | 0 | 1 | inputLB_
Safety_Total_2In_PressureSensor_Arrive | 0 | I | 0 | 2 | pressureSensorLB_
Safety_Total_2In_PressureSensor_Warn | 0 | I | 0 | 3 | pressureSensorLB_
StartPhyButton | 0 | I | 0 | 4 | inputLB_
StopPhyButton | 0 | I | 0 | 5 | inputLB_
PausePhyButton | 0 | I | 0 | 6 | inputLB_
ResetPhyButton | 0 | I | 0 | 7 | inputLB_
ScrewNozzle_2In2Out_Nozzle_Arrive | 0 | I | 1 | 0 | nozzleCTRL_
ScrewNozzle_2In2Out_Nozzle_Warn | 0 | I | 1 | 1 | nozzleCTRL_
AssemConnect | 0 | I | 1 | 2 | inputLB_
AssemHandshake | 0 | I | 1 | 3 | inputLB_
AssemSafe | 0 | I | 1 | 4 | inputLB_
AssemError | 0 | I | 1 | 5 | inputLB_
Feeder1 | 0 | I | 1 | 6 | inputLB_
Feeder2 | 0 | I | 1 | 7 | inputLB_
ScrewTorque | 0 | I | 2 | 0 | inputLB_
ScrewFinish | 0 | I | 2 | 1 | inputLB_
ScrewReady | 0 | I | 2 | 2 | inputLB_
ScrewStart | 0 | I | 2 | 3 | inputLB_
ScrewError | 0 | I | 2 | 4 | inputLB_
ScrewInverse | 0 | I | 2 | 5 | inputLB_
ScrewDataFinish | 0 | I | 2 | 6 | inputLB_
NoScrewInHand | 0 | I | 2 | 7 | inputLB_
Shelf3 | 0 | I | 3 | 0 | inputLB_
Shelf2 | 0 | I | 3 | 1 | inputLB_
Shelf1 | 0 | I | 3 | 2 | inputLB_
Light_Gate_Safety | 0 | I | 3 | 3 | inputLB_
Feeder1_2In2Out_Cylinder_In | 0 | I | 3 | 4 | cylinderCTRL_
Feeder1_2In2Out_Cylinder_Out | 0 | I | 3 | 5 | cylinderCTRL_
Feeder2_2In2Out_Cylinder_In | 0 | I | 3 | 6 | cylinderCTRL_
Feeder2_2In2Out_Cylinder_Out | 0 | I | 3 | 7 | cylinderCTRL_
Safety_GreenLight | 0 | O | 0 | 0 | outputCB_
Safety_YellowLight | 0 | O | 0 | 1 | outputCB_
Safety_RedLight | 0 | O | 0 | 2 | outputCB_
Safety_Buzzer | 0 | O | 0 | 3 | outputBTN_
StartPhyButtonLamp | 0 | O | 0 | 4 | outputCB_
StopPhyButtonLamp | 0 | O | 0 | 5 | outputCB_
PausePhyButtonLamp | 0 | O | 0 | 6 | outputCB_
ResetPhyButtonLamp | 0 | O | 0 | 7 | outputCB_
ScrewNozzle_2In2Out_Nozzle_Vacuum | 0 | O | 1 | 0 | nozzleCTRL_
ScrewNozzle_2In2Out_Nozzle_BreakVacuum | 0 | O | 1 | 1 | nozzleCTRL_
ToAssemConn | 0 | O | 1 | 2 | outputCB_
ToAssemHandshake | 0 | O | 1 | 3 | outputCB_
ToAssemSafe | 0 | O | 1 | 4 | outputCB_
ToAssemError | 0 | O | 1 | 5 | outputCB_
[C0_O014] | 0 | O | 1 | 6 |  
[C0_O015] | 0 | O | 1 | 7 |  
ScrewParam1 | 0 | O | 2 | 0 | outputCB_
ScrewParam2 | 0 | O | 2 | 1 | outputCB_
ScrewParam3 | 0 | O | 2 | 2 | outputCB_
SetScrewStart | 0 | O | 2 | 3 | outputCB_
SetScrewInverse | 0 | O | 2 | 4 | outputCB_
[C0_O021] | 0 | O | 2 | 5 |  
[C0_O022] | 0 | O | 2 | 6 |  
ResetScrew | 0 | O | 2 | 7 | outputCB_
ChgHeadSignal1 | 0 | O | 3 | 0 | outputCB_
ChgHeadSignal2 | 0 | O | 3 | 1 | outputCB_
[C0_O026] | 0 | O | 3 | 2 |  
KeepScrewSignal | 0 | O | 3 | 3 | outputCB_
Feeder2_2In2Out_Cylinder_SetOut | 0 | O | 3 | 4 | cylinderCTRL_
Feeder2_2In2Out_Cylinder_SetIn | 0 | O | 3 | 5 | cylinderCTRL_
Feeder1_2In2Out_Cylinder_SetIn | 0 | O | 3 | 6 | cylinderCTRL_
Feeder1_2In2Out_Cylinder_SetOut | 0 | O | 3 | 7 | cylinderCTRL_


