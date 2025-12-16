以下是螺絲機專案中螺絲鎖付狀態機**AutoSeqences**的程式部分:

```
protected override void AutoSequence()
        {
            try
            {
                ErrorMessage = string.Empty;
                #region Local Param
                List<MotionType> cpMotionTypes = null;
                List<string> cpMotionList = null;
                string cp1 = null, cp2 = null;
                RobotPosition cpOffset = null;
                RobotPosition robotPos = null;
                RobotReturnData robotReturnData = null;
                ScrewInfo tmpScrewInfo = null;
                Dictionary<MotionAxis, double> tmpPos = null;
                PressureResult pressureResult = PressureResult.None;
                #endregion Local Param

                switch (autoState)
                {
                    case ScrewState.Initial:
                        #region Initial
                        ActionDevice = screwMachine.Robot.Name;
                        FormSelectProductType formSelectProduct = new FormSelectProductType()
                        {
                            PassSFIS = communicationVar.PassSFIS,
                            PassDigitalTwin = communicationVar.PassDigitalTwin
                        };
                        if (formSelectProduct.ShowDialog().Equals(DialogResult.OK))
                        {
                            communicationVar.PassSFIS = formSelectProduct.PassSFIS;
                            communicationVar.PassDigitalTwin = formSelectProduct.PassDigitalTwin;
                            communicationVar.ProductTypeFromService = formSelectProduct.ProductType;
                            communicationVar.ChangingProductType = ScrewInfo.ParseToProductType(formSelectProduct.ProductType);
                            screwMachine.ScrewForm.UpdateScrewResultRow(communicationVar.ChangingProductType);
                            if (!string.IsNullOrEmpty(communicationVar.ProductTypeFromService) && communicationVar.ProductTypeFromService != AppConfiguration.GetInstance().CurrentReceipe)
                            {
                                screwMachine.ReceipeChange(communicationVar.ProductTypeFromService);
                            }
                            screwMachine.ScrewForm.UpdateMessage(UpdateMessageType.ProductType,
                                formSelectProduct.ProductType, string.Empty, formSelectProduct.ProductType, formSelectProduct.ProductType);
                            cpMotionTypes = new List<MotionType> { MotionType.Go, MotionType.Move, MotionType.Go, MotionType.Move };
                            cpMotionList = new List<string>() { PointNames.Mid_HomeToFeeder, PointNames.Home, PointNames.Safe_CheckBit, PointNames.CheckBit };
                            cpOffset = new RobotPosition();
                            robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(motionSpeed, cpMotionTypes.ToArray(), cpMotionList, cpOffset, 0);
                            if (robotReturnData.IsSuccess) GoToNewAutoState(ScrewState.InitialCheck);
                            else GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                        }
                        else GoToNewAutoState(ScrewState.Initial);
                        #endregion Initial
                        break;
                    case ScrewState.CheckBitAgain:
                        #region CheckBitAgain
                        screwForm.ShowMessage("取下後按OK，設備將會繼續動作！", "取下手臂上的快換頭");
                        robotReturnData = screwMachine.Robot.Fcn14_MoveToPointOffset(motionSpeed, MotionType.Move, PointNames.CheckBit, new RobotPosition());
                        if (robotReturnData.IsSuccess) GoToNewAutoState(ScrewState.InitialCheck);
                        else GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                        #endregion CheckBitAgain
                        break;
                    case ScrewState.InitialCheck:
                        #region InitialCheck
                        productRoundStart = DateTime.Now;
                        //cyberCloneActStatus[ActionStatusType.CheckAndChangeScrewHead].StartTime = productRoundStart;
                        Thread.Sleep(100);
                        communicationVar.HasScrewInHand = !noScrewInHand.State;
                        communicationVar.PathString_ProductScrewEnd.Clear();
                        communicationVar.PathString_MoveMode_ProductScrewEnd.Clear();
                        communicationVar.PathString_MoveMode_ProductScrewEnd.Add(MotionType.Move);
                        communicationVar.RobotCurPoint = PointNames.CheckBit;
                        communicationVar.IsSystemStart = true;

                        if (communicationVar.HasScrewInHand)
                        {
                            robotReturnData = screwMachine.Robot.Fcn14_MoveToPointOffset(motionSpeed, MotionType.Move, PointNames.Safe_CheckBit, new RobotPosition());
                            if (robotReturnData.IsSuccess)
                            {
                                communicationVar.RobotCurPoint = PointNames.Safe_CheckBit;
                                GoToErrorState(ErrorState_Screw.RemoveScrewHead_SY003);
                            }
                            else GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                        }
                        else
                        {
                            communicationVar.ChangingScrewHeadInfo = communicationVar.GetScrewHeadInfo(communicationVar.ChangingProductType);
                            if ((!communicationVar.PassSFIS || !communicationVar.PassDigitalTwin) && ScrewInfo.ParseToProductType(AppConfiguration.GetInstance().CurrentReceipe) == communicationVar.CurrentProductType)
                            {
                                GoToNewAutoState(ScrewState.GetInfoFromDT);
                            }
                            else GoToNewAutoState(ScrewState.MoveToSnapScrewHead);
                        }
                        #endregion InitialCheck
                        break;
                    case ScrewState.ProduceRoundStartAndCheck:
                        #region ProduceRoundCheck
                        productRoundStart = DateTime.Now;
                        //cyberCloneActStatus[ActionStatusType.CheckAndChangeScrewHead].StartTime = productRoundStart;
                        AutoInitialCCD.ResetImageViewer();
                        communicationVar.NeedDoubleChkDigitalTwin = communicationVar.PassDigitalTwin;
                        communicationVar.ProductBarcode = string.Empty;
                        communicationVar.AssemblyIndexFromService = 0;
                        communicationVar.ScrewIndex = 0;
                        GoToNewAutoState(ScrewState.GetInfoFromDT);
                        #endregion ProduceRoundCheck
                        break;
                    case ScrewState.GetInfoFromDT:
                        #region GetInfoFromDT
                        //if (communicationVar.HasScrewInHand)
                        //{
                        //    if (communicationVar.PassDigitalTwin)
                        //    {
                        //        communicationVar.NeedDoubleChkDigitalTwin = true;
                        //        GoToNewAutoState(ScrewState.MoveToSafeFeeder);
                        //    }
                        //    else
                        //    {
                        //        if (!communicationVar.ScrewResultSignal
                        //            || !string.IsNullOrEmpty(communicationVar.ProductTypeFromService))
                        //        {
                        //            CheckPrePorductIsCheckRoute();
                        //            GetInfromationFromDitialTwin();
                        //        }
                        //    }
                        //}
                        //else if (communicationVar.PassDigitalTwin)
                        if (communicationVar.PassDigitalTwin)
                        {
                            communicationVar.NeedDoubleChkDigitalTwin = true;
                            if (communicationVar.ProductTypeFromService.Equals(ScrewInfo.FRONTIER)
                                || communicationVar.ProductTypeFromService.Equals(ScrewInfo.ELLINGTONS)
                                || communicationVar.ProductTypeFromService.Equals(ScrewInfo.CARLO)
                                || communicationVar.ProductTypeFromService.Equals(ScrewInfo.CARLONEXT)
                                || communicationVar.ProductTypeFromService.Equals(ScrewInfo.TODDMB)
                                || communicationVar.ProductTypeFromService.Equals(ScrewInfo.TODDADPT))
                            {
                                communicationVar.ChangingProductType = ScrewInfo.ParseToProductType(communicationVar.ProductTypeFromService);
                                communicationVar.ChangingScrewHeadInfo = communicationVar.GetScrewHeadInfo(communicationVar.ChangingProductType);
                                if (communicationVar.CurrentScrewHeadInfo.IsEqual(communicationVar.ChangingScrewHeadInfo)) GoToNewAutoState(ScrewState.PreSuctionScrew);
                                else if (communicationVar.HasScrewInHand) GoToNewAutoState(ScrewState.PutScrewHeadBack);
                                else GoToNewAutoState(ScrewState.MoveToSnapScrewHead);
                            }
                            else
                            {
                                GoToNewAutoState(ScrewState.ChkHandshake);
                            }
                        }
                        else 
                        {
                            CheckPrePorductIsCheckRoute();
                            GetInfromationFromDitialTwin();
                        }
                        #endregion GetInfoFromDT
                        break;
                    case ScrewState.PutScrewHeadBack:
                        #region PutScrewHeadBack
                        //確認架子上放置起子頭的情況
                        if (!CheckScrewShelf(shelf1.State, shelf2.State, shelf3.State, communicationVar.CurrentScrewHeadInfo.ScrewHeadIndex))
                            GoToErrorState(ErrorState_Screw.ShelfHasScrewHead_SY004);
                        else GoToNewAutoState(ScrewState.PutScrewHeadBack_CpMove);
                        #endregion PutScrewHeadBack
                        break;
                    case ScrewState.PutScrewHeadBack_CpMove:
                        #region PutScrewHeadBack_CpMove
                        //robotPos = screwMachine.Robot.GetPointPositionByName<RobotPosition>(communicationVar.ChangeBitPoint);
                        robotPos = screwMachine.Robot.GetPointPositionByName<RobotPosition>(communicationVar.CurrentScrewHeadInfo.ChangeBitPoint);
                        cp1 = robotPos.ReplacePosIntoNewData(MotionAxis.Z, ThreadCommunicationVar.SAFETY_Z_OF_SHELF)
                                      .GetCPString(putBackScrewHead.Speed);
                        cpMotionList = new List<string>();
                        cpMotionList.AddRange(communicationVar.PathString_ProductScrewEnd);
                        cpMotionList.Add(PointNames.Safe_CheckBit, cp1, communicationVar.CurrentScrewHeadInfo.ChangeBitPoint);

                        cpMotionTypes = new List<MotionType>();
                        cpMotionTypes.AddRange(communicationVar.PathString_MoveMode_ProductScrewEnd);
                        cpMotionTypes.Add(MotionType.Move, MotionType.Move);
                        robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(putBackScrewHead, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                        if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                        else GoToNewAutoState(ScrewState.PutScrewHeadBack_ChkShelfHasScrew);
                        #endregion PutScrewHeadBack_CpMove
                        break;
                    case ScrewState.PutScrewHeadBack_ChkShelfHasScrew:
                        #region PutScrewHeadBack_ChkShelfHasScrew
                        communicationVar.PathString_ProductScrewEnd.Clear();
                        communicationVar.PathString_MoveMode_ProductScrewEnd.Clear();
                        communicationVar.PathString_MoveMode_ProductScrewEnd.Add(MotionType.Move);
                        robotPos = screwMachine.Robot.GetCurrentPosition<RobotPosition>();
                        communicationVar.RobotZ_ForCP = (decimal)robotPos._currentZ + ThreadCommunicationVar.Z_DISTANCE_OF_GOBACK_FROM_PUT_SCREWHEAD;
                        //if (!CheckScrewShelf(shelf1.State, shelf2.State, shelf3.State, communicationVar.ScrewHeadIndexInHand, false))
                        //    GoToErrorState(ErrorState_Screw.ScrewIndexNotMatch_SY007);
                        //else if (!communicationVar.IsScrewHeadOnShelf)
                        //{
                        //    GoToErrorState(ErrorState_Screw.ShelfDoesntHaveScrewHead_SY009);
                        //}
                        if (CheckScrewShelf(shelf1.State, shelf2.State, shelf3.State, communicationVar.CurrentScrewHeadInfo.ScrewHeadIndex))
                        {
                            GoToErrorState(ErrorState_Screw.ShelfDoesntHaveScrewHead_SY009);
                        }
                        else
                        {
                            //快換頭解鎖
                            LockScrewHeadInHand(false);
                            //破真空(預期可以鬆開快換頭)
                            screwNozzle.BreakVacuum();
                            Thread.Sleep(500);
                            screwNozzle.BreakVacuum_Off();

                            robotReturnData = null;
                            //上移一點距離
                            robotReturnData = screwMachine.Robot.Fcn17_MoveToWorldPosition(putBackScrewHead, MotionType.Move, robotPos.ReplacePosIntoNewData(MotionAxis.Z, communicationVar.RobotZ_ForCP));
                            if (!robotReturnData.IsSuccess)
                            {
                                GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                            }
                            else GoToNewAutoState(ScrewState.PutScrewHeadBack_ChkShelfHasScrewAgain);
                        }
                        #endregion PutScrewHeadBack_ChkShelfHasScrew
                        break;
                    case ScrewState.PutScrewHeadBack_ChkShelfHasScrewAgain:
                        #region PutScrewHeadBack_ChkShelfHasScrewAgain
                        //if (!CheckScrewShelf(shelf1.State, shelf2.State, shelf3.State, communicationVar.ScrewHeadIndexInHand, false))
                        //{
                        //    GoToErrorState(ErrorState_Screw.ScrewIndexNotMatch_SY007);
                        //}
                        //else if (communicationVar.IsScrewHeadOnShelf)
                        //{
                        //    GoToNewAutoState(ScrewState.GetScrewHead);
                        //}
                        //else GoToErrorState(ErrorState_Screw.ShelfDoesntHaveScrewHead_SY009);
                        if (CheckScrewShelf(shelf1.State, shelf2.State, shelf3.State, communicationVar.CurrentScrewHeadInfo.ScrewHeadIndex))
                            GoToErrorState(ErrorState_Screw.ShelfDoesntHaveScrewHead_SY009);
                        else
                        {
                            communicationVar.RobotCurPoint = communicationVar.ChangingScrewHeadInfo.ChangeBitPoint;
                            int assemblyIndex = communicationVar.AssemblyIndexFromService > 0 ? communicationVar.AssemblyIndexFromService : 1;
                            int screwIndex = communicationVar.ScrewIndex > 0 ? communicationVar.ScrewIndex : 1;
                            communicationVar.ChangingScrewHeadInfo = communicationVar.GetScrewHeadInfo(communicationVar.ChangingProductType, assemblyIndex, screwIndex);
                            GoToNewAutoState(ScrewState.MoveToSnapScrewHead);
                        }
                        #endregion PutScrewHeadBack_ChkShelfHasScrewAgain
                        break;
                    case ScrewState.MoveToSnapScrewHead:
                        #region ChkScrewHeadCode
                        //Move through safe check bit to snap point of screw head on shelf by different position
                        if (communicationVar.RobotCurPoint.Equals(PointNames.Home))
                        {
                            cpMotionList = new List<string>() { PointNames.Safe_CheckBit, communicationVar.ChangingScrewHeadInfo.SnapHeadCode };
                            cpMotionTypes = new List<MotionType>() { MotionType.Go, MotionType.Go };
                        }
                        else if (communicationVar.RobotCurPoint.Equals(PointNames.Safe_Feeder))
                        {
                            cpMotionList = new List<string>() { PointNames.Mid_HomeToFeeder, PointNames.Home, PointNames.Safe_CheckBit, communicationVar.ChangingScrewHeadInfo.SnapHeadCode };
                            cpMotionTypes = new List<MotionType>() { MotionType.Go, MotionType.Move, MotionType.Go, MotionType.Go };
                        }
                        else if (communicationVar.RobotCurPoint.Equals(PointNames.CheckBit))
                        {
                            cpMotionList = new List<string>() { PointNames.Safe_CheckBit, communicationVar.ChangingScrewHeadInfo.SnapHeadCode };
                            cpMotionTypes = new List<MotionType>() { MotionType.Move, MotionType.Go };
                        }
                        else if (communicationVar.RobotCurPoint.StartsWith(ScrewHeadInfo.DEFAULT_CHANGEBIT_STR)) //放起子頭的位置
                        {
                            robotPos = screwMachine.Robot.GetCurrentPosition<RobotPosition>();
                            cp1 = robotPos.ReplacePosIntoNewData(MotionAxis.Z, ThreadCommunicationVar.SAFETY_Z_OF_SHELF)
                                  .GetCPString(motionSpeed.Speed);
                            cpMotionList = new List<string>() { cp1, communicationVar.ChangingScrewHeadInfo.SnapHeadCode };
                            cpMotionTypes = new List<MotionType>() { MotionType.Move, MotionType.Go };
                        }
                        else 
                        {
                            GoToErrorState(ErrorState_Screw.UnexpectRobotPos_SY006);
                            break;
                        }
                        robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(motionSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                        if (robotReturnData.IsSuccess) GoToNewAutoState(ScrewState.ChkScrewHeadCode);
                        else GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                        #endregion ChkScrewHeadCode
                        break;
                    case ScrewState.ChkScrewHeadCode:
                        #region ChkScrewHeadCode
                        string headCode = string.Empty;
                        
                        TakePictureResult snapHeadResult = screwMachine.ScrewHeadCode.TakePicture(communicationVar.ProductBarcode);
                        switch(snapHeadResult)
                        {
                            case TakePictureResult.CameraError:
                                GoToErrorState(ErrorState_Screw.TakePictureFail_Camera_V0002);
                                break;
                            case TakePictureResult.LightError:
                                GoToErrorState(ErrorState_Screw.TakePictureFail_Light_V0003);
                                break;
                            case TakePictureResult.Success:
                                VisionImage imgScrewHeadCode = screwMachine.ScrewHeadCode.nIViewer.imageViewer.Image;
                                bool firstHeadCodeResult = false, secondHeadCodeResult = false;
                                
                                firstHeadCodeResult = screwMachine.ImgCptreMgr_ScrewHeadCode
                                    .Receipe2ImgCaptureUnits[ScrewInfo.ParseToProductType(communicationVar.ChangingProductType)]["ScrewHead"].ImgProcBuilder.Session.run(imgScrewHeadCode);
                                if (!firstHeadCodeResult)
                                {
                                    secondHeadCodeResult = screwMachine.ImgCptreMgr_ScrewHeadCode
                                        .Receipe2ImgCaptureUnits[ScrewInfo.ParseToProductType(communicationVar.ChangingProductType)]["ScrewHead_2"].ImgProcBuilder.Session.run(imgScrewHeadCode);
                                }
                                if (!firstHeadCodeResult && !secondHeadCodeResult)
                                {
                                    communicationVar.ImgProcFailCount++;
                                    if (communicationVar.ImgProcFailCount > ThreadCommunicationVar.IMG_PROC_FAIL_LIMIT)
                                        GoToErrorState(ErrorState_Screw.ImageProcFail_V0004);
                                    else GoToNewAutoState(ScrewState.ChkScrewHeadCode);
                                }
                                else
                                {
                                    string snapCodeStr = string.Empty;
                                    if (firstHeadCodeResult)
                                    {
                                        communicationVar.ImgProcFailCount = 0;
                                        snapCodeStr = screwMachine.ImgCptreMgr_ScrewHeadCode
                                            .Receipe2ImgCaptureUnits[ScrewInfo.ParseToProductType(communicationVar.ChangingProductType)]["ScrewHead"].ImgProcBuilder.Session.Msg;
                                    }
                                    else if (secondHeadCodeResult)
                                    {
                                        communicationVar.ImgProcFailCount = 0;
                                        snapCodeStr = screwMachine.ImgCptreMgr_ScrewHeadCode
                                            .Receipe2ImgCaptureUnits[ScrewInfo.ParseToProductType(communicationVar.ChangingProductType)]["ScrewHead_2"].ImgProcBuilder.Session.Msg;
                                    }
                                    if (!string.IsNullOrEmpty(snapCodeStr))
                                    {
                                        string[] arr = MtdCV.ImgProcMsg.GetContents("DMR", snapCodeStr);
                                        if (arr != null && arr.Length > 0)
                                           headCode = MtdCV.ImgProcMsg.GetVar("Data", arr);
                                    }
                                } 
                                break;
                        }
                        
                        if (!string.IsNullOrEmpty(headCode))
                        {
                            if (communicationVar.ChangingScrewHeadInfo.ScrewHeadCode.Equals(headCode))
                                GoToNewAutoState(ScrewState.GetScrewHead);
                            else
                                GoToErrorState(ErrorState_Screw.ScrewHeadCodeNotMatch_SY007, "Correct screw head code should be " + communicationVar.ChangingScrewHeadInfo.ScrewHeadCode);
                        }
                        #endregion ChkScrewHeadCode
                        break;
                    case ScrewState.GetScrewHead:
                        #region GetScrewHead
                        if (CheckScrewShelf(shelf1.State, shelf2.State, shelf3.State, communicationVar.ChangingScrewHeadInfo.ScrewHeadIndex))
                        {
                            GoToErrorState(ErrorState_Screw.ShelfDoesntHaveScrewHead_SY005);
                        }
                        else GoToNewAutoState(ScrewState.GetScrewHead_CpMove);
                        #endregion GetScrewHead
                        break;
                    case ScrewState.GetScrewHead_CpMove:
                        #region GetScrewHead_CpMove
                        robotPos = screwMachine.Robot.GetCurrentPosition<RobotPosition>();
                        cp1 = robotPos.ReplacePosIntoNewData(MotionAxis.Z, ThreadCommunicationVar.Z_DISTANCE_OF_GOBACK_FROM_GET_SCREWHEAD)
                              .GetCPString(putBackScrewHead.Speed);
                        robotPos = null;
                        //tmpScrewInfo = communicationVar.GetScrewInfo(communicationVar.ChangingProductType, communicationVar.MachineType, 1, 1);
                        //robotPos = screwMachine.Robot.GetPointPositionByName<RobotPosition>(tmpScrewInfo.ChangeBitPoint);
                        robotPos = screwMachine.Robot.GetPointPositionByName<RobotPosition>(communicationVar.ChangingScrewHeadInfo.ChangeBitPoint);
                        cp2 = robotPos.ReplacePosIntoNewData(MotionAxis.Z, ThreadCommunicationVar.Z_DISTANCE_OF_GOBACK_FROM_GET_SCREWHEAD)
                              .GetCPString(putBackScrewHead.Speed);
                        cpMotionList = new List<string>();
                        cpMotionList.AddRange(communicationVar.PathString_ProductScrewEnd);
                        cpMotionList.Add(cp1, cp2);
                        //cpMotionList.Add(tmpScrewInfo.ChangeBitPoint);
                        cpMotionList.Add(communicationVar.ChangingScrewHeadInfo.ChangeBitPoint);
                        cpMotionTypes = new List<MotionType>();
                        cpMotionTypes.AddRange(communicationVar.PathString_MoveMode_ProductScrewEnd);
                        cpMotionTypes.Add(MotionType.Move, MotionType.Move);

                        robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(putBackScrewHead, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                        if (!robotReturnData.IsSuccess)
                        {
                            GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorCode.ToString() + Environment.NewLine + robotReturnData.ErrorStatement);
                        }
                        else
                        {
                            communicationVar.RobotZ_ForCP = (decimal)robotPos._currentZ + ThreadCommunicationVar.Z_DISTANCE_OF_GOBACK_FROM_PUT_SCREWHEAD;
                            LockScrewHeadInHand(true);
                            robotPos = null;
                            robotPos = robotReturnData.CurrentPosition;
                            robotReturnData = null;
                            robotReturnData = screwMachine.Robot.Fcn17_MoveToWorldPosition(putBackScrewHead, MotionType.Move, robotPos.ReplacePosIntoNewData(MotionAxis.Z, communicationVar.RobotZ_ForCP));
                            if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorCode.ToString() + Environment.NewLine + robotReturnData.ErrorStatement);
                            else GoToNewAutoState(ScrewState.GetScrewHead_ChkShelfNoScrew);
                        }
                        #endregion GetScrewHead_CpMove
                        break;
                    case ScrewState.GetScrewHead_ChkShelfNoScrew:
                        #region GetScrewHead_ChkShelfNoScrew
                        //if (!CheckScrewShelf(shelf1.State, shelf2.State, shelf3.State, communicationVar.ChangingScrewHeadIndex, true))
                        //    GoToErrorState(ErrorState_Screw.ScrewIndexNotMatch_SY007);
                        //else if (communicationVar.IsScrewHeadOnShelf)
                        //{
                        //    GoToErrorState(ErrorState_Screw.ShelfHasScrewHead_SY010);
                        //}
                        if (!CheckScrewShelf(shelf1.State, shelf2.State, shelf3.State, communicationVar.ChangingScrewHeadInfo.ScrewHeadIndex))
                        {
                            GoToErrorState(ErrorState_Screw.ShelfHasScrewHead_SY010);
                        }
                        else
                        {
                            //communicationVar.ScrewHeadIndex = communicationVar.ChangingScrewHeadIndex;
                            //communicationVar.HasScrewInHand = true;
                            //communicationVar.ScrewHeadIndexInHand = communicationVar.ChangingScrewHeadIndex;
                            communicationVar.CurrentProductType = communicationVar.ChangingProductType;
                            robotPos = screwMachine.Robot.GetCurrentPosition<RobotPosition>();
                            cp1 = robotPos.ReplacePosIntoNewData(MotionAxis.Z, ThreadCommunicationVar.SAFETY_Z_OF_SHELF)
                                    .GetCPString(putBackScrewHead.Speed);
                            int assemblyIndex = communicationVar.AssemblyIndexFromService > 0 ? communicationVar.AssemblyIndexFromService : 1;
                            int screwIndex = communicationVar.ScrewIndex > 0 ? communicationVar.ScrewIndex : 1;
                            tmpScrewInfo = communicationVar.GetScrewInfo(communicationVar.ChangingProductType, communicationVar.MachineType, assemblyIndex, screwIndex);
                            if (tmpScrewInfo.IsSelfScrew)
                            {
                                cpMotionList = new List<string>
                                {
                                    { cp1, PointNames.Safe_CheckBit, PointNames.Home}
                                };
                                cpMotionTypes = new List<MotionType>
                                {
                                    { MotionType.Move, MotionType.Move, MotionType.Go }
                                };
                            }
                            else
                            {
                                cpMotionList = new List<string>
                                {
                                    { cp1, PointNames.Safe_CheckBit, PointNames.Home, PointNames.Mid_HomeToFeeder, PointNames.Safe_Feeder }
                                };
                                cpMotionTypes = new List<MotionType>
                                {
                                    { MotionType.Move, MotionType.Move, MotionType.Go, MotionType.Move, MotionType.Go }
                                };
                            }
                            robotReturnData = null;
                            robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(motionSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                            if (!robotReturnData.IsSuccess)
                            {
                                communicationVar.RobotCurPoint = string.Empty;
                                GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                            }
                            else
                            {
                                if (tmpScrewInfo.IsSelfScrew) communicationVar.RobotCurPoint = PointNames.Home;
                                else communicationVar.RobotCurPoint = PointNames.Safe_Feeder;
                                communicationVar.ProductTypeFromService = ScrewInfo.ParseToProductType(communicationVar.CurrentProductType);
                                communicationVar.HasScrewInHand = true;
                                communicationVar.CurrentScrewHeadInfo = communicationVar.ChangingScrewHeadInfo;
                                GoToNewAutoState(ScrewState.GetScrewHead_ChgHeadFinish);
                            }
                        }
                        #endregion GetScrewHead_ChkShelfNoScrew
                        break;
                    case ScrewState.GetScrewHead_ChgHeadFinish:
                        #region GetScrewHead_ChgHeadFinish
                        if (communicationVar.PassDigitalTwin
                                    || screwMachine.DigitalTwinController.DigitalTwinChangeFinish(communicationVar.DtProductType, true))
                        {
                            screwMachine.ReceipeChange(ScrewInfo.ParseToProductType(communicationVar.CurrentProductType));
                            GoToNewAutoState(ScrewState.PreSuctionScrew);
                        }
                        else GoToErrorState(ErrorState_Screw.DigitalTwinCommunication_DT001);
                        #endregion GetScrewHead_ChgHeadFinish
                        break;
                    case ScrewState.PreSuctionScrew:
                        #region PreSuctionScrew
                        tmpScrewInfo = communicationVar.GetScrewInfo(communicationVar.CurrentProductType, communicationVar.MachineType, 1, 1);
                        if (tmpScrewInfo.IsSelfScrew) GoToNewAutoState(ScrewState.ChkHandshake);
                        else if (string.IsNullOrEmpty(tmpScrewInfo.FeederPoint) || string.IsNullOrEmpty(tmpScrewInfo.ScrewType)) GoToErrorState(ErrorState_Screw.GetScrewInfoFail_SY002);
                        else if (!tmpScrewInfo.FeederHasScrew(feeder1.State, feeder2.State))
                        {
                            GoToErrorState(ErrorState_Screw.DoesntHaveScrewOnFeeder_F0001);
                        }
                        else
                        {
                            robotPos = screwMachine.Robot.GetPointPositionByName<RobotPosition>(tmpScrewInfo.FeederPoint);
                            communicationVar.RobotZ_ForCP = (decimal)robotPos._currentZ + ThreadCommunicationVar.Z_DISTANCE_OF_FEDDER_SAFETY;
                            cp1 = robotPos.ReplacePosIntoNewData(MotionAxis.Z, communicationVar.RobotZ_ForCP).GetCPString(motionSpeed.Speed);
                            cpMotionList = new List<string>
                            {
                                { cp1, tmpScrewInfo.FeederPoint }
                            };
                            cpMotionTypes = new List<MotionType>
                            {
                                { MotionType.Go, MotionType.Move }
                            };
                            robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(getScrewSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                            if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                            else
                            {
                                screwNozzle.Vacuum();
                                setScrewInverse.WriteState(true);
                                setScrewStart.WriteState(true);
                                screwInverse.IsOnWithTimeout(1000);
                                screwStart.IsOnWithTimeout(1000);
                                Thread.Sleep(1200);
                                communicationVar.GetFirstScrew = true;
                                cp1 = robotPos.ReplacePosIntoNewData(MotionAxis.Z, communicationVar.RobotZ_ForCP).GetCPString(getScrewSpeed.Speed);
                                cpMotionList.Clear();
                                cpMotionList.Add(cp1, PointNames.Safe_Feeder);
                                cpMotionTypes.Clear();
                                cpMotionTypes.Add(MotionType.Move, MotionType.Go);
                                robotReturnData = null;
                                robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(getScrewSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                                if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                                else
                                {
                                    GoToNewAutoState(ScrewState.ChkHandshake);
                                }
                                cyberCloneActStatus[ActionStatusType.CheckAndChangeScrewHead].EndTime = DateTime.Now;
                                CyberCloneFiniteStatus(cyberCloneActStatus[ActionStatusType.CheckAndChangeScrewHead]);
                            }
                        }
                        #endregion PreSuctionScrew
                        break;
                    case ScrewState.MoveToSafeFeeder:
                        #region MoveToSafeFeeder
                        if (communicationVar.RobotCurPoint.Equals(PointNames.CheckBit))
                        {
                            tmpScrewInfo = communicationVar.GetScrewInfo(communicationVar.CurrentProductType, communicationVar.MachineType, 1, 1);
                            if (tmpScrewInfo.IsSelfScrew)
                            {
                                cpMotionList = new List<string>()
                                { PointNames.Safe_CheckBit, PointNames.Home};
                                cpMotionTypes = new List<MotionType>()
                                { MotionType.Move, MotionType.Go};
                                robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(motionSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                                if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                                else GoToNewAutoState(ScrewState.PreSuctionScrew);
                            }
                            else
                            {
                                cpMotionList = new List<string>()
                                { PointNames.Safe_CheckBit, PointNames.Home, PointNames.Mid_HomeToFeeder, PointNames.Safe_Feeder };
                                cpMotionTypes = new List<MotionType>()
                                { MotionType.Move, MotionType.Go, MotionType.Move, MotionType.Go};
                                robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(motionSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                                if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                                else GoToNewAutoState(ScrewState.PreSuctionScrew);
                            }
                        }
                        else GoToNewAutoState(ScrewState.PreSuctionScrew);
                        #endregion MoveToSafeFeeder
                        break;
                    case ScrewState.ChkHandshake:
                        #region ChkHandshake
                        if (communicationVar.HandshakeType.Equals(AssemHandshakeType.HandshakeOn)) 
                        {
                            if (!assemSafe.State) GoToErrorState(ErrorState_Screw.AssemRobotNotAtSafetyPos_H0004);
                            else
                            {
                                communicationVar.HandshakeRequestType = AssemHandshakeType.HandshakeOn;
                                GoToNewAutoState(ScrewState.InitialScrewInfo);
                            }
                        }
                        else
                        {
                            Thread.Sleep(200);
                            GoToNewAutoState(ScrewState.ChkHandshake);
                        }
                        #endregion ChkHandshake
                        break;
                    case ScrewState.InitialScrewInfo:
                        #region InitialScrewInfo
                        
                        cyberCloneActStatus[ActionStatusType.GetInformation].StartTime = DateTime.Now;
                        if (!WebServiceFunc.GetInstance().GetAssemblyIndex()) 
                        { 
                            GoToErrorState(ErrorState_Screw.GetInfoFromServiceFail_S0001, 
                                "ErrorCode:" + WebServiceFunc.GetInstance().ErrorCode + Environment.NewLine
                                + "ErrorMsg:" + WebServiceFunc.GetInstance().ErrorMsg + Environment.NewLine
                                + "ReturnMsg:" + WebServiceFunc.GetInstance().ReturnMsg); 
                        }
                        else
                        {
                            communicationVar.AssemblyIndexFromService = WebServiceFunc.GetInstance().AssemblyIndex;
                            if (communicationVar.HasScrewInHand)
                            {
                                if (communicationVar.PassDigitalTwin || !communicationVar.NeedDoubleChkDigitalTwin)
                                    GoToNewAutoState(ScrewState.InitialScrewInfo_GetSfisProductType);
                                else
                                {
                                    bool digitalTwinResult = screwMachine.DigitalTwinController.DigitalTwinProductType(communicationVar.ProductTypeFromService);
                                    communicationVar.DtReturnMsg = screwMachine.DigitalTwinController.ReturnMessage;
                                    communicationVar.DtProductType = screwMachine.DigitalTwinController.DT_ProductType;
                                    communicationVar.DtChange = screwMachine.DigitalTwinController.DT_ChangeProductType;
                                    if (!digitalTwinResult) GoToErrorState(ErrorState_Screw.DigitalTwinCommunication_DT001, communicationVar.DtReturnMsg);
                                    else
                                    {
                                        screwMachine.ScrewForm.UpdateMessage(UpdateMessageType.ProductType, null, communicationVar.DtProductType, null, communicationVar.DtProductType);
                                        if (CheckChangeInfoFromDT(communicationVar.DtProductType, communicationVar.CurrentProductType, communicationVar.DtChange))
                                        {
                                            GoToNewAutoState(ScrewState.InitialScrewInfo_GetSfisProductType);
                                        }
                                        else
                                        {
                                            communicationVar.ChangingProductType = ScrewInfo.ParseToProductType(communicationVar.DtProductType);
                                            GoToNewAutoState(ScrewState.InitialScrewInfo_DropScrew);
                                        }
                                    }
                                }
                            }
                        }
                        #endregion InitialScrewInfo
                        break;
                    case ScrewState.InitialScrewInfo_GetSfisProductType:
                        #region InitialScrewInfo_GetSfisProductType
                        GetProductTypeFromService();
                        if (communicationVar.HasScrewInHand)
                        {
                            if (communicationVar.CurrentProductType.Equals(ScrewInfo.ParseToProductType(communicationVar.ProductTypeFromService)))
                            {
                                if (communicationVar.AssemblyIndexFromService == 1) screwMachine.ScrewForm.UpdateScrewResultRow(communicationVar.CurrentProductType);
                                communicationVar.ScrewIndex = 1;
                                communicationVar.IsHandshakeEarly = false;
                                GoToNewAutoState(ScrewState.GetScrewInfo);
                            }
                            else
                            {
                                communicationVar.ChangingProductType = ScrewInfo.ParseToProductType(communicationVar.ProductTypeFromService);
                                tmpScrewInfo = communicationVar.GetScrewInfo(communicationVar.CurrentProductType, communicationVar.MachineType, 1, 1);
                                robotReturnData = screwMachine.Robot.Fcn04_MoveToPoint(motionSpeed, MotionType.Go, tmpScrewInfo.DropScrewPoint, 0);
                                if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                                else GoToNewAutoState(ScrewState.InitialScrewInfo_DropScrew);
                            }
                        }
                        else
                        {
                            communicationVar.ChangingProductType = ScrewInfo.ParseToProductType(communicationVar.ProductTypeFromService);
                            communicationVar.ChangingScrewHeadInfo = communicationVar.GetScrewHeadInfo(communicationVar.ChangingProductType);
                            GoToNewAutoState(ScrewState.MoveToSnapScrewHead);
                        }
                        #endregion InitialScrewInfo_GetSfisProductType
                        break;
                    case ScrewState.InitialScrewInfo_DropScrew:
                        #region InitialScrewInfo_DropScrew
                        pressureResult = screwNozzle.BreakVacuumWithCheck();
                        Thread.Sleep(500);
                        switch(pressureResult)
                        {
                            default:
                                GoToErrorState(ErrorState_Screw.NozzleBrkVacuumFail_N0002);
                                break;
                            case PressureResult.None:
                                screwNozzle.BreakVacuum_Off();
                                robotReturnData = screwMachine.Robot.Fcn04_MoveToPoint(motionSpeed, MotionType.Go, PointNames.Safe_Feeder, 0);
                                if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                                else 
                                {
                                    communicationVar.PathString_ProductScrewEnd.Clear();
                                    communicationVar.PathString_ProductScrewEnd.Add(PointNames.Mid_HomeToFeeder, PointNames.Home);
                                    communicationVar.PathString_MoveMode_ProductScrewEnd.Clear();
                                    communicationVar.PathString_MoveMode_ProductScrewEnd.Add(MotionType.Go, MotionType.Move, MotionType.Go);
                                    GoToNewAutoState(ScrewState.PutScrewHeadBack);
                                }
                                break;
                        }
                        #endregion InitialScrewInfo_DropScrew
                        break;
                    case ScrewState.GetScrewInfo:
                        #region GetScrewInfo
                        communicationVar.CurrentScrewInfo = communicationVar.GetScrewInfo(communicationVar.CurrentProductType, communicationVar.MachineType, communicationVar.AssemblyIndexFromService, communicationVar.ScrewIndex);
                        if (communicationVar.CurrentScrewInfo.AssemblyIndex == 1 && communicationVar.CurrentScrewInfo.ScrewIndex == 1)
                        {
                            communicationVar.ClearScrewResult();
                            screwMachine.ScrewForm.ClearScrewResult();
                        }
                        if (communicationVar.CurrentScrewInfo.PType == ProduceType.None) GoToErrorState(ErrorState_Screw.GetScrewInfoFail_SY002);
                        else if (communicationVar.CurrentScrewInfo.PassType == ScrewPassType.PassAll) 
                        {
                            if (communicationVar.CurrentScrewInfo.IsLastScrew) GoToNewAutoState(ScrewState.ProduceRoundEnd);
                            else
                            {
                                communicationVar.ScrewIndex++;
                                GoToNewAutoState(ScrewState.GetScrewInfo);
                            }
                        }
                        else if (!communicationVar.CurrentScrewInfo.ScrewHeadIndex.Equals(communicationVar.CurrentScrewHeadInfo.ScrewHeadIndex)) //需要換頭
                        {
                            communicationVar.ChangingScrewHeadInfo = communicationVar.GetScrewHeadInfo(communicationVar.CurrentScrewInfo.PType, communicationVar.CurrentScrewInfo.ScrewHeadIndex);
                            GoToNewAutoState(ScrewState.PutScrewHeadBack);
                        }
                        else 
                        {
                            robotPos = screwMachine.Robot.GetPointPositionByName<RobotPosition>(communicationVar.CurrentScrewInfo.SnapPoint);
                            if (robotPos == null) GoToErrorState(ErrorState_Screw.RobotConnect_R0002);
                            else 
                            {
                                GoToNewAutoState(ScrewState.ChgScrewDriverParam);
                                //if (!screwMachine.EyeInHand.GetVisionFeatureWorldPos(robotPos.TransToMotionAxisValuePair(), communicationVar.GoldenVisionFeature, out tmpPos))
                                //    GoToErrorState(ErrorState_Screw.GetVisionFeatureFail_V0001);
                                //else
                                //{
                                //    communicationVar.Pos_of_VisionFeature.Clear();
                                //    communicationVar.Pos_of_VisionFeature._currentX = tmpPos[MotionAxis.X];
                                //    communicationVar.Pos_of_VisionFeature._currentY = tmpPos[MotionAxis.Y];
                                //    //communicationVar.SimplifiedCalStart = communicationVar.CurrentProductType.Equals(ProduceType.FRONTIER)
                                //    //                                      && communicationVar.AssemblyIndexFromService.Equals(1)
                                //    //                                      && communicationVar.ScrewIndex.Equals(1)
                                //    //                                      && !communicationVar.AllScrewNeedAlignment;
                                //    GoToNewAutoState(ScrewState.ChgScrewDriverParam);
                                //}
                            }
                        }
                        #endregion GetScrewInfo
                        break;
                    case ScrewState.ChgScrewDriverParam:
                        #region ChgScrewDriverParam
                        List<bool> screwParam = communicationVar.CurrentScrewInfo.GetScrewDriverParam(communicationVar.CurrentScrewInfo.NeedInverse);
                        SetScrewParams(screwParam);
                        GoToNewAutoState(ScrewState.SuctionScrew);
                        //cyberCloneActStatus[ActionStatusType.GetInformation].ActName = communicationVar.CurrentScrewInfo.PType.ToString() + "_" + communicationVar.CurrentScrewInfo.AssemblyIndex.ToString() + "_" + communicationVar.CurrentScrewInfo.ScrewIndex.ToString();
                        cyberCloneActStatus[ActionStatusType.GetInformation].EndTime = DateTime.Now;
                        CyberCloneFiniteStatus(cyberCloneActStatus[ActionStatusType.GetInformation]);
                        #endregion ChgScrewDriverParam
                        break;
                    case ScrewState.SuctionScrew:
                        #region SuctionScrew
                        ActionDevice = screwMachine.Robot.Name;
                        if (communicationVar.CurrentScrewInfo.IsSelfScrew
                            || (communicationVar.GetFirstScrew && communicationVar.CurrentScrewInfo.ScrewIndex == 1))
                        {
                            GoToNewAutoState(ScrewState.MoveToSnapPos);
                        }
                        else //if (!communicationVar.GetFirstScrew || communicationVar.CurrentScrewInfo.ScrewIndex > 1)
                        {
                            if (!communicationVar.CurrentScrewInfo.FeederHasScrew(feeder1.State, feeder2.State)) GoToErrorState(ErrorState_Screw.DoesntHaveScrewOnFeeder_F0001);
                            else
                            {
                                robotPos = screwMachine.Robot.GetPointPositionByName<RobotPosition>(communicationVar.CurrentScrewInfo.FeederPoint);
                                cp1 = robotPos.ReplacePosIntoNewData(MotionAxis.Z, ThreadCommunicationVar.SAFETY_Z_OF_FEEDER).GetCPString(motionSpeed.Speed);
                                cpMotionList = new List<string>() { PointNames.Safe_Feeder, cp1, communicationVar.CurrentScrewInfo.FeederPoint };
                                cpMotionTypes = new List<MotionType>() { MotionType.Go, MotionType.Go, MotionType.Move };
                                robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(motionSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                                if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                                else GoToNewAutoState(ScrewState.SuctionScrew_NozzleVacuum);
                            }
                        }
                        //else GoToNewAutoState(ScrewState.ChangeSnapProcessMode);

                        #endregion SuctionScrew
                        break;
                    case ScrewState.SuctionScrew_NozzleVacuum:
                        #region SuctionScrew_NozzleVacuum
                        ActionDevice = screwNozzle.GetName();
                        screwNozzle.Vacuum();
                        setScrewInverse.WriteState(true);
                        setScrewStart.WriteState(true);
                        screwInverse.IsOnWithTimeout(1000);
                        screwStart.IsOnWithTimeout(1000);
                        Thread.Sleep(1200);
                        robotPos = screwMachine.Robot.GetPointPositionByName<RobotPosition>(communicationVar.CurrentScrewInfo.FeederPoint);
                        robotReturnData = screwMachine.Robot.Fcn17_MoveToWorldPosition(getScrewSpeed, MotionType.Move,robotPos.ReplacePosIntoNewData(MotionAxis.Z, ThreadCommunicationVar.SAFETY_Z_OF_FEEDER));
                        if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                        else GoToNewAutoState(ScrewState.MoveToSnapPos);
                        #endregion SuctionScrew_NozzleVacuum
                        break;
                    case ScrewState.MoveToSnapPos:
                        #region MoveToSnapPos
                        ActionDevice = screwMachine.Robot.Name;
                        cyberCloneActStatus[ActionStatusType.SnapAndImgProcess].StartTime = DateTime.Now;
                        if (communicationVar.CurrentScrewInfo.IsSelfScrew)
                        {
                            if (communicationVar.CurrentScrewInfo.ScrewMappingIndex > 0)
                            {
                                GoToNewAutoState(ScrewState.CalculateScrewStartPos);
                                break;
                            }
                            else
                            {
                                if (communicationVar.UpperToWorkSafety[communicationVar.CurrentProductType])
                                {
                                    robotPos = screwMachine.Robot.GetPointPositionByName<RobotPosition>(communicationVar.CurrentScrewInfo.SnapPoint);
                                    RobotPosition robotUp = robotPos.ReplacePosIntoNewData(MotionAxis.Z, ThreadCommunicationVar.SAFETY_Z_OF_WORK_REGION);
                                    cpMotionList = new List<string>() { robotUp.GetCPString(motionSpeed.Speed), communicationVar.CurrentScrewInfo.SnapPoint };
                                    cpMotionTypes = new List<MotionType>() { MotionType.Go, MotionType.Move };
                                    robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(motionSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                                }
                                else robotReturnData = screwMachine.Robot.Fcn04_MoveToPoint(motionSpeed, MotionType.Go, communicationVar.CurrentScrewInfo.SnapPoint, 0);

                            }
                        }
                        else
                        {
                            if (communicationVar.UpperToWorkSafety[communicationVar.CurrentProductType])
                            {
                                robotPos = screwMachine.Robot.GetPointPositionByName<RobotPosition>(communicationVar.CurrentScrewInfo.SnapPoint);
                                RobotPosition robotUp = robotPos.ReplacePosIntoNewData(MotionAxis.Z, ThreadCommunicationVar.SAFETY_Z_OF_WORK_REGION);
                                cpMotionList = new List<string>()
                                    { PointNames.Safe_Feeder, PointNames.Mid_HomeToFeeder, PointNames.Home, robotPos.GetCPString(),  communicationVar.CurrentScrewInfo.SnapPoint};
                                cpMotionTypes = new List<MotionType>()
                                    { MotionType.Go, MotionType.Go, MotionType.Move, MotionType.Go, MotionType.Move};
                                robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(motionSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                            }
                            else
                            {
                                cpMotionList = new List<string>()
                                    { PointNames.Safe_Feeder, PointNames.Mid_HomeToFeeder, PointNames.Home,  communicationVar.CurrentScrewInfo.SnapPoint};
                                cpMotionTypes = new List<MotionType>()
                                    { MotionType.Go, MotionType.Go, MotionType.Move, MotionType.Go};
                                robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(motionSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                            }
                        }
                        
                        if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                        else
                        {
                            setScrewStart.WriteState(false);
                            setScrewInverse.WriteState(false);
                            screwStart.IsOffWithTimeout(1000);
                            screwInverse.IsOffWithTimeout(1000);
                            if (communicationVar.CurrentScrewInfo.IsSelfScrew)
                                GoToNewAutoState(ScrewState.SnapAndImgProc);
                            else
                            {
                                pressureResult = screwNozzle.VacuumWithCheck();
                                switch (pressureResult)
                                {
                                    default:
                                        communicationVar.AbnormalVacuumTimes++;
                                        cpMotionList.Clear();
                                        cpMotionTypes.Clear();
                                        if (communicationVar.UpperToWorkSafety[communicationVar.CurrentProductType])
                                        {
                                            robotPos = screwMachine.Robot.GetCurrentPosition<RobotPosition>();
                                            RobotPosition robotUp = robotPos.ReplacePosIntoNewData(MotionAxis.Z, ThreadCommunicationVar.SAFETY_Z_OF_WORK_REGION);
                                            cpMotionList.Add(robotPos.GetCPString());
                                            cpMotionTypes.Add(MotionType.Move);
                                        }
                                        cpMotionList.Add(PointNames.Home, PointNames.Mid_HomeToFeeder, PointNames.Safe_Feeder, communicationVar.CurrentScrewInfo.DropScrewPoint);
                                        cpMotionTypes.Add(MotionType.Go, MotionType.Move, MotionType.Go, MotionType.Go);
                                        
                                        robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(motionSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                                        if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                                        else GoToNewAutoState(ScrewState.NozzleBrkVacuumCheck);
                                        break;
                                    case PressureResult.Arrived:
                                        communicationVar.AbnormalVacuumTimes = 0;
                                        GoToNewAutoState(ScrewState.SnapAndImgProc);
                                        break;
                                }
                            }
                        }
                        #endregion MoveToSnapPos
                        break;
                    case ScrewState.NozzleBrkVacuumCheck:
                        #region NozzleBrkVacuumCheck
                        ActionDevice = screwNozzle.GetName();
                        pressureResult = screwNozzle.BreakVacuumWithCheck();
                        switch (pressureResult)
                        {
                            default:
                                GoToErrorState(ErrorState_Screw.NozzleBrkVacuumFail_N0002);
                                break;
                            case PressureResult.None:
                                screwNozzle.BreakVacuum_Off();
                                robotReturnData = screwMachine.Robot.Fcn04_MoveToPoint(motionSpeed, MotionType.Go, PointNames.Safe_Feeder, 0);
                                if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                                else if (communicationVar.AbnormalVacuumTimes < communicationVar.SuctionScrewRetryLimit)
                                {
                                    if (communicationVar.CurrentScrewInfo.ScrewIndex == 1) communicationVar.GetFirstScrew = false;
                                    GoToNewAutoState(ScrewState.SuctionScrew);
                                }
                                else GoToErrorState(ErrorState_Screw.NozzleVacuumFail_N0001);
                                break;
                        }
                        #endregion NozzleBrkVacuumCheck
                        break;
                    case ScrewState.SnapAndImgProc:
                        #region SnapAndImgProc
                        ActionDevice = screwMachine.ImgCptreMgr_CameraLightInHand.Receipe2ImgCaptureUnits[ScrewInfo.ParseToProductType(communicationVar.CurrentProductType)][communicationVar.CurrentScrewInfo.ImgProcName].CameraLight.UsageName;
                        TakePictureResult takePictureResult = communicationVar.CurrentScrewInfo.CcdLightModule.TakePicture(communicationVar.ProductBarcode);
                        switch (takePictureResult)
                        {
                            case TakePictureResult.CameraError:
                                GoToErrorState(ErrorState_Screw.TakePictureFail_Camera_V0002);
                                break;
                            case TakePictureResult.LightError:
                                GoToErrorState(ErrorState_Screw.TakePictureFail_Light_V0003);
                                break;
                            case TakePictureResult.Success:
                                VisionImage img = screwMachine.CameraLightInHand.nIViewer.imageViewer.Image;
                                if (!screwMachine.ImgCptreMgr_CameraLightInHand
                                    .Receipe2ImgCaptureUnits[ScrewInfo.ParseToProductType(communicationVar.CurrentProductType)][communicationVar.CurrentScrewInfo.ImgProcName].ImgProcBuilder.Session.run(img))
                                {
                                    communicationVar.ImgProcFailCount++;
                                    if (communicationVar.ImgProcFailCount > ThreadCommunicationVar.IMG_PROC_FAIL_LIMIT)
                                        GoToErrorState(ErrorState_Screw.ImageProcFail_V0004);
                                    else GoToNewAutoState(ScrewState.SnapAndImgProc);
                                }
                                else
                                {
                                    communicationVar.VisionFeaturePos = screwMachine.ImgCptreMgr_CameraLightInHand
                                        .Receipe2ImgCaptureUnits[ScrewInfo.ParseToProductType(communicationVar.CurrentProductType)][communicationVar.CurrentScrewInfo.ImgProcName].GetFeaturePos(ThreadCommunicationVar.IMG_PROC_FEATURE_NAME);
                                    communicationVar.ImgProcFailCount = 0;
                                    GoToNewAutoState(ScrewState.PosCompensation);
                                }
                                break;
                        }
                        #endregion SnapAndImgProc
                        break;
                    case ScrewState.PosCompensation:
                        #region PosCompensation
                        ActionDevice = screwMachine.Robot.Name;
                        RobotPosition robotPosition = screwMachine.Robot.GetCurrentPosition<RobotPosition>();
                        if (robotPosition == null) GoToErrorState(ErrorState_Screw.RobotConnect_R0002);
                        else
                        {
                            robotPos = (RobotPosition)robotPosition;
                            tmpPos = new Dictionary<MotionAxis, double>();
                            double tmpDist, tmpAngle;
                            CalCompensationResult compensationResult = screwMachine.EyeInHand.GetWorldPositionForAlignment(communicationVar.CurrentScrewInfo.ToolShift, ThreadCommunicationVar.GOLDEN_FIDUCIAL_NAME, 
                                communicationVar.VisionFeaturePos, robotPos.TransToMotionAxisValuePair(), out tmpPos, out tmpDist, out tmpAngle);
                            switch (compensationResult)
                            {
                                default:
                                    communicationVar.Z_SafetyPos_Of_ScrewTouch = 0;
                                    if (communicationVar.CompensationFailCount > ThreadCommunicationVar.COMPENSATION_FAIL_LIMIT)
                                    {
                                        GoToErrorState(ErrorState_Screw.AlignmentFail_A0001, compensationResult.ToString());
                                    }
                                    else
                                    {
                                        communicationVar.CompensationFailCount++;
                                        GoToNewAutoState(ScrewState.SnapAndImgProc);
                                    }
                                    break;
                                case CalCompensationResult.Success:
                                    communicationVar.CompensationFailCount = 0;
                                    communicationVar.CurrentScrewInfo.CompensationScrewPos._currentX = tmpPos[MotionAxis.X];
                                    communicationVar.CurrentScrewInfo.CompensationScrewPos._currentY = tmpPos[MotionAxis.Y];
                                    communicationVar.CurrentScrewInfo.CompensationScrewPos._currentZ = tmpPos[MotionAxis.Z];
                                    communicationVar.CurrentScrewInfo.CompensationScrewPos._currentU = tmpPos[MotionAxis.U];
                                    communicationVar.CurrentScrewInfo.CompensationScrewPos._currentV = tmpPos[MotionAxis.V];
                                    communicationVar.CurrentScrewInfo.CompensationScrewPos._currentW = tmpPos[MotionAxis.W];
                                    StringBuilder log = new StringBuilder();
                                    log.Append("Product:" + communicationVar.ProductBarcode + ",AssemblyIndex:" + communicationVar.CurrentScrewInfo.AssemblyIndex.ToString() + ",ScrewIndex:" + communicationVar.CurrentScrewInfo.ScrewIndex.ToString())
                                       .AppendLine("CompensationPos:" + communicationVar.CurrentScrewInfo.CompensationScrewPos.ConvertToStringWithDot());
                                    GoToNewAutoState(ScrewState.CalculateScrewStartPos, log.ToString());
                                    break;
                            }
                        }
                        //cyberCloneActStatus[ActionStatusType.SnapAndImgProcess].ActName = communicationVar.CurrentScrewInfo.SnapPoint;
                        cyberCloneActStatus[ActionStatusType.SnapAndImgProcess].ActDevice = screwMachine.ImgCptreMgr_CameraLightInHand.Receipe2ImgCaptureUnits[ScrewInfo.ParseToProductType(communicationVar.CurrentProductType)][communicationVar.CurrentScrewInfo.ImgProcName].CameraLight.CCD.GetCcdName();
                        cyberCloneActStatus[ActionStatusType.SnapAndImgProcess].EndTime = DateTime.Now;
                        CyberCloneFiniteStatus(cyberCloneActStatus[ActionStatusType.SnapAndImgProcess]);
                        #endregion PosCompensation
                        break;
                    case ScrewState.CalculateScrewStartPos:
                        #region CalculateScrewStartPos
                        if (communicationVar.CurrentScrewInfo.ScrewMappingIndex > 0)
                        {
                            tmpScrewInfo = communicationVar.GetScrewInfo(communicationVar.CurrentScrewInfo.PType, communicationVar.CurrentScrewInfo.MachineType, communicationVar.CurrentScrewInfo.AssemblyIndex, communicationVar.CurrentScrewInfo.ScrewMappingIndex);
                            communicationVar.Z_SafetyPos_Of_ScrewTouch = (decimal)tmpScrewInfo.ScrewEndPosition._currentZ + communicationVar.CurrentScrewInfo.ScrewZ_SaftyOffset;
                            communicationVar.CurrentScrewInfo.CompensationScrewPos = tmpScrewInfo.CompensationScrewPos.ReplacePosIntoNewData(MotionAxis.Z, (decimal)tmpScrewInfo.ScrewEndPosition._currentZ);
                        }
                        else communicationVar.Z_SafetyPos_Of_ScrewTouch = (decimal)communicationVar.CurrentScrewInfo.CompensationScrewPos._currentZ + communicationVar.CurrentScrewInfo.ScrewZ_SaftyOffset;

                        communicationVar.CurrentScrewInfo.CompensationScrewPos._currentX += (double)communicationVar.CurrentScrewInfo.ScrewOffset_X;
                        communicationVar.CurrentScrewInfo.CompensationScrewPos._currentY += (double)communicationVar.CurrentScrewInfo.ScrewOffset_Y;
                        GoToNewAutoState(ScrewState.MoveToScrewStartPos);
                        #endregion CalculateScrewStartPos
                        break;
                    case ScrewState.MoveToScrewStartPos:
                        #region MoveToScrewStartPos
                        //cyberCloneActStatus[ActionStatusType.Screwing].StartTime = DateTime.Now;
                        robotPos = screwMachine.Robot.GetCurrentPosition<RobotPosition>();

                        //額外拉高到工作區安全位 (如果需要)
                        string safetyCp = string.Empty;
                        cp1 = communicationVar.CurrentScrewInfo.CompensationScrewPos.ReplacePosIntoNewData(MotionAxis.Z, robotPos._currentZ).GetCPString();
                        if (communicationVar.UpperToWorkSafety[communicationVar.CurrentProductType])
                        {
                            safetyCp = robotPos.ReplacePosIntoNewData(MotionAxis.Z, ThreadCommunicationVar.SAFETY_Z_OF_WORK_REGION).GetCPString();
                            cp1 = communicationVar.CurrentScrewInfo.CompensationScrewPos.ReplacePosIntoNewData(MotionAxis.Z, ThreadCommunicationVar.SAFETY_Z_OF_WORK_REGION).GetCPString();
                        }
                        cpMotionList = new List<string>();
                        cpMotionTypes = new List<MotionType>();
                        if (!string.IsNullOrEmpty(safetyCp))
                        {
                            cpMotionList.Add(safetyCp);
                            cpMotionTypes.Add(MotionType.Go);
                        }
                        if (communicationVar.IsPassScrewing)
                        {
                            cp2 = communicationVar.CurrentScrewInfo.CompensationScrewPos.ReplacePosIntoNewData(MotionAxis.Z, communicationVar.Z_SafetyPos_Of_ScrewTouch).GetCPString();
                            
                            cpMotionList.Add( cp1, cp2);
                            cpMotionTypes.Add( MotionType.Go, MotionType.Move );
                            robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(compensationCpMoveSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                            if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                        }
                        if (communicationVar.CurrentScrewInfo.IsSelfScrew) //針對自帶螺絲, 需要先尋螺絲頭
                        {
                            cp2 = communicationVar.CurrentScrewInfo.CompensationScrewPos.ReplacePosIntoNewData(MotionAxis.Z, communicationVar.Z_SafetyPos_Of_ScrewTouch).GetCPString();
                            cpMotionList.Add(cp1, cp2);
                            cpMotionTypes.Add(MotionType.Go, MotionType.Move);
                            
                            robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(compensationCpMoveSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                            if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                            else
                            {
                                if (communicationVar.IsPassScrewing) GoToNewAutoState(ScrewState.ChkSingleScrewResult);
                                else
                                {
                                    if (communicationVar.CurrentScrewInfo.NeedInverse)
                                    {
                                        //反轉向下
                                        setScrewInverse.WriteState(true);
                                        screwInverse.IsOnWithTimeout(400);
                                    }
                                    else
                                    {
                                        //正轉向下
                                        setScrewInverse.WriteState(false);
                                        screwInverse.IsOffWithTimeout(400);
                                    }
                                    setScrewStart.WriteState(true);
                                    screwStart.IsOnWithTimeout(400);
                                    robotPos = communicationVar.CurrentScrewInfo.CompensationScrewPos;
                                    robotReturnData = screwMachine.Robot.Fcn17_MoveToWorldPosition(screwSpeed, MotionType.Move, robotPos);
                                    Thread.Sleep(600); //多轉1.5圈 = 1圈400ms (in 150rpm)
                                    setScrewStart.WriteState(false);
                                    setScrewInverse.WriteState(false);
                                    screwStart.IsOffWithTimeout(1000);
                                    screwInverse.IsOffWithTimeout(1000);
                                    screwReady.IsOnWithTimeout(1000);
                                    if (!robotReturnData.IsSuccess)
                                    {
                                        GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                                        break;
                                    }
                                    screwParam = communicationVar.CurrentScrewInfo.GetScrewDriverParam(false);
                                    SetScrewParams(screwParam);
                                    if (!communicationVar.IsPassScReader) screwMachine.ScReader.EnableReadData(ScrewInfo.SCREW_CTRL_NAME);
                                    GoToNewAutoState(ScrewState.StartScrew);
                                }
                            }
                        }
                        else
                        {
                            cp2 = communicationVar.CurrentScrewInfo.CompensationScrewPos.GetCPString(compensationCpMoveSpeed.Speed);
                            cpMotionList.Add(cp1, cp2);
                            cpMotionTypes.Add(MotionType.Go, MotionType.Move);
                            robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(motionSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                            if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                            else if (communicationVar.IsPassScrewing) GoToNewAutoState(ScrewState.ChkSingleScrewResult);
                            else
                            {
                                if (!communicationVar.IsPassScReader) screwMachine.ScReader.EnableReadData(ScrewInfo.SCREW_CTRL_NAME);
                                GoToNewAutoState(ScrewState.StartScrew);
                            }
                        }
                        #endregion MoveToScrewStartPos
                        break;
                    case ScrewState.StartScrew:
                        #region StartScrew
                        communicationVar.CurrentScrewInfo.ScrewEndPosition._currentZ = communicationVar.CurrentScrewInfo.CompensationScrewPos._currentZ + (double)communicationVar.CurrentScrewInfo.DeepDistance;
                        robotPos = communicationVar.CurrentScrewInfo.CompensationScrewPos.ReplacePosIntoNewData(MotionAxis.Z, communicationVar.CurrentScrewInfo.ScrewEndPosition._currentZ);
                        communicationVar.DetectScrewSignalStart = true;
                        setScrewStart.WriteState(true);
                        screwStart.IsOnWithTimeout(1000);
                        robotReturnData = screwMachine.Robot.Fcn17_MoveToWorldPosition(screwSpeed, MotionType.Move, robotPos, true);
                        if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                        else GoToNewAutoState(ScrewState.ScrewEnd);
                        #endregion StartScrew
                        break;
                    case ScrewState.ScrewEnd:
                        #region ScrewEnd
                        if (!communicationVar.DetectScrewSignalFinish) GoToNewAutoState(ScrewState.ScrewEnd);
                        else if (communicationVar.CurrentScrewInfo.IsSelfScrew) GoToNewAutoState(ScrewState.ReadScrewResult);
                        else GoToNewAutoState(ScrewState.ScrewEnd_ChkNozzle);
                        #endregion ScrewEnd
                        break;
                    case ScrewState.ScrewEnd_ChkNozzle:
                        #region ScrewEnd_ChkNozzle
                        pressureResult = screwNozzle.BreakVacuumWithCheck();
                        switch(pressureResult)
                        {
                            default:
                                GoToErrorState(ErrorState_Screw.NozzleBrkVacuumFail_N0002);
                                break;
                            case PressureResult.None:
                                screwNozzle.BreakVacuum_Off();
                                GoToNewAutoState(ScrewState.ReadScrewResult);
                                break;
                        }
                        #endregion ScrewEnd_ChkNozzle
                        break;
                    case ScrewState.ReadScrewResult:
                        #region ReadScrewResult
                        screwReady.IsOnWithTimeout(1000);
                        //if (!communicationVar.IsPassScReader) screwMachine.ScReader.ReadData(ScrewInfo.SCREW_CTRL_NAME);
                        if (!communicationVar.IsPassScReader && !screwMachine.ScReader.ReadDataFromRegister(ScrewInfo.SCREW_CTRL_NAME))
                        {
                            communicationVar.CurrentScrewInfo.ScrewEndTorque = 0;
                            communicationVar.CurrentScrewInfo.ScrewTurns = 0;
                            GoToErrorState(ErrorState_Screw.ScrewControllerReadFail_SC002);
                        }
                        else
                        {
                            if (communicationVar.IsPassScReader)
                            {
                                communicationVar.CurrentScrewInfo.ScrewEndTorque = 6;
                                communicationVar.CurrentScrewInfo.ScrewTurns = 1100;
                            }
                            else
                            {
                                communicationVar.CurrentScrewInfo.ScrewEndTorque = screwMachine.ScReader.Torque;
                                communicationVar.CurrentScrewInfo.ScrewTurns = screwMachine.ScReader.Turns;
                            }
                            //Update final torque and turns to Form
                            ScrewResult result = new ScrewResult()
                            {
                                Type = communicationVar.CurrentScrewInfo.PType,
                                ScrewName = communicationVar.CurrentScrewInfo.GetScrewName(),
                                Torque = communicationVar.CurrentScrewInfo.ScrewEndTorque,
                                Turns = communicationVar.CurrentScrewInfo.ScrewTurns
                            };
                            screwMachine.ScrewForm.UpdateScrewResult(result);
                            GoToNewAutoState(ScrewState.ChkSingleScrewResult, "Product:"+communicationVar.ProductBarcode+Environment.NewLine+"Torque:" + communicationVar.CurrentScrewInfo.ScrewEndTorque.ToString() + ",Turns:" + communicationVar.CurrentScrewInfo.ScrewTurns.ToString());
                        }
                        #endregion ReadScrewResult
                        break;
                    case ScrewState.ChkSingleScrewResult:
                        #region ChkSingleScrewResult
                        ActionDevice = "ScrewController";
                        if (communicationVar.CurrentScrewInfo.IsSelfScrew)
                        {
                            robotPos = communicationVar.CurrentScrewInfo.CompensationScrewPos.ReplacePosIntoNewData(MotionAxis.Z, ThreadCommunicationVar.SAFETY_Z_OF_WORK_REGION);
                            robotReturnData = screwMachine.Robot.Fcn17_MoveToWorldPosition(motionSpeed, MotionType.Move, robotPos);
                        }
                        else
                        {
                            //如果要拉高
                            decimal safetyPos = communicationVar.Z_SafetyPos_Of_ScrewTouch;
                            if (communicationVar.UpperToWorkSafety[communicationVar.CurrentProductType])
                            {
                                safetyPos = ThreadCommunicationVar.SAFETY_Z_OF_WORK_REGION;
                            }
                            cp1 = communicationVar.CurrentScrewInfo.CompensationScrewPos.ReplacePosIntoNewData(MotionAxis.Z, safetyPos).GetCPString(motionSpeed.Speed);
                            cpMotionList = new List<string>() { cp1, PointNames.Home, PointNames.Mid_HomeToFeeder };
                            cpMotionTypes = new List<MotionType>() { MotionType.Move, MotionType.Go, MotionType.Move };
                            robotReturnData = screwMachine.Robot.Fcn05_MoveToPointCP(motionSpeed, cpMotionTypes.ToArray(), cpMotionList, new RobotPosition(), 0);
                        }

                        if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                        else
                        {
                            if (communicationVar.IsPassScrewing)
                            {
                                communicationVar.ScrewResultSignal = true;
                                GoToNewAutoState(ScrewState.ChkScrewProc);
                            }
                            else
                            {
                                communicationVar.CurrentScrewInfo.ScrewResult = communicationVar.ResultOfScrewSignal;
                                if (!communicationVar.ResultOfScrewSignal)
                                {
                                    communicationVar.ScrewResultSignal = false;
                                    communicationVar.CurrentScrewInfo.ScrewFail = ErrorState_Screw.ScrewStripped_SC004.ToString();
                                    GoToErrorState(ErrorState_Screw.ScrewStripped_SC004);
                                }
                                else if (communicationVar.CurrentScrewInfo.ScrewTurns < communicationVar.CurrentScrewInfo.TurnsLimit) //
                                {
                                    communicationVar.ScrewResultSignal = false;
                                    communicationVar.CurrentScrewInfo.ScrewFail = ErrorState_Screw.ScrewNotLockIn_SC003.ToString();
                                    GoToErrorState(ErrorState_Screw.ScrewNotLockIn_SC003, "Turns:" + communicationVar.CurrentScrewInfo.ScrewTurns.ToString() + ",Lower Limit:" + communicationVar.CurrentScrewInfo.TurnsLimit.ToString());
                                }
                                else
                                {
                                    communicationVar.ScrewResultSignal = true;
                                    communicationVar.ResultOfScrewSignal = false;
                                    GoToNewAutoState(ScrewState.ChkScrewProc);
                                }
                            }
                        }
                        #endregion ChkSingleScrewResult
                        break;
                    case ScrewState.ChkScrewProc:
                        #region ChkScrewProc
                        
                        if (!communicationVar.ScrewResultSignal)
                        {
                            communicationVar.ScrewIndex++;
                            GoToNewAutoState(ScrewState.ProduceRoundEnd);
                        }
                        else if (communicationVar.CurrentScrewInfo.EarlyHandshake) //(HandShakeEarly(communicationVar.CurrentProductType, communicationVar.AssemblyIndexFromService, communicationVar.ScrewIndex))
                        {
                            communicationVar.ScrewIndex++;
                            GoToNewAutoState(ScrewState.HandshakeEarly);
                        }
                        else if (!communicationVar.CurrentScrewInfo.IsLastScrew)
                        {
                            communicationVar.ScrewIndex++;
                            GoToNewAutoState(ScrewState.GetScrewInfo);
                        }
                        else GoToNewAutoState(ScrewState.ProduceRoundEnd);
                        //cyberCloneActStatus[ActionStatusType.Screwing].ActName = communicationVar.CurrentScrewInfo.ScrewType + "_" + communicationVar.CurrentScrewInfo.ScrewIndex.ToString();
                        cyberCloneActStatus[ActionStatusType.Screwing].EndTime = DateTime.Now;
                        CyberCloneFiniteStatus(cyberCloneActStatus[ActionStatusType.Screwing]);
                        #endregion ChkScrewProc
                        break;
                    case ScrewState.ProduceRoundEnd:
                        #region ProduceRoundEnd
                        ActionDevice = screwMachine.Robot.Name;
                        if (communicationVar.CurrentScrewInfo.IsSelfScrew) robotReturnData = screwMachine.Robot.Fcn04_MoveToPoint(motionSpeed, MotionType.Go, PointNames.Home, 0);
                        else robotReturnData = screwMachine.Robot.Fcn04_MoveToPoint(motionSpeed, MotionType.Go, PointNames.Safe_Feeder, 0);

                        if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                        else
                        {
                            
                            if (!communicationVar.IsHandshakeEarly)
                            {
                                communicationVar.HandshakeRequestType = AssemHandshakeType.HandshakeOff;
                                GoToNewAutoState(ScrewState.ProduceRoundEnd_WaitAssemHandshakeOff);
                            }
                            else GoToNewAutoState(ScrewState.ProduceRoundEnd_IsLastScrewOfProduce);
                        }
                        #endregion ProduceRoundEnd
                        break;
                    case ScrewState.ProduceRoundEnd_WaitAssemHandshakeOff:
                        #region ProduceRoundEnd_WaitAssemHandshakeOff
                        if (communicationVar.HandshakeType == AssemHandshakeType.HandshakeOff) GoToNewAutoState(ScrewState.ProduceRoundEnd_IsLastScrewOfProduce);
                        else GoToNewAutoState(ScrewState.ProduceRoundEnd_WaitAssemHandshakeOff);
                        #endregion ProduceRoundEnd_WaitAssemHandshakeOff
                        break;
                    case ScrewState.ProduceRoundEnd_IsLastScrewOfProduce:
                        #region ProduceRoundEnd_IsLastScrewOfProduce
                        communicationVar.IsHandshakeEarly = false;
                        communicationVar.GetFirstScrew = false;
                        communicationVar.PathString_ProductScrewEnd.Clear();
                        communicationVar.PathString_MoveMode_ProductScrewEnd.Clear();
                        if (!communicationVar.CurrentScrewInfo.IsSelfScrew)
                        {
                            communicationVar.PathString_ProductScrewEnd.Add(PointNames.Mid_HomeToFeeder, PointNames.Home);
                            communicationVar.PathString_MoveMode_ProductScrewEnd.Add(MotionType.Go, MotionType.Move, MotionType.Go);
                            communicationVar.RobotCurPoint = PointNames.Home;
                        }
                        else
                        {
                            communicationVar.PathString_MoveMode_ProductScrewEnd.Add(MotionType.Go);
                            communicationVar.RobotCurPoint = PointNames.Safe_Feeder;
                        }
                        string screwResult = communicationVar.ScrewResultSignal ? "Success" : "Fail";
                        WebServiceFunc.GetInstance().SetAssemblyScrewResult(screwResult);
                        if (communicationVar.IsLastScrewOfProduce())
                        {
                            CyberCloneTestStatus();
                            Uuid = string.Empty;
                            GoToNewAutoState(ScrewState.ProduceRoundStartAndCheck);
                        }
                        else
                        {
                            GoToNewAutoState(ScrewState.ChkHandshake);
                        }
                        #endregion ProduceRoundEnd_IsLastScrewOfProduce
                        break;
                    case ScrewState.HandshakeEarly:
                        #region HandshakeEarly
                        ActionDevice = screwMachine.Robot.Name;
                        communicationVar.HandshakeRequestType = AssemHandshakeType.HandshakeOff;
                        robotReturnData = screwMachine.Robot.Fcn04_MoveToPoint(motionSpeed, MotionType.Go, PointNames.Safe_Feeder, 0);
                        if (!robotReturnData.IsSuccess) GoToErrorState(ErrorState_Screw.RobotMotion_R0001, robotReturnData.ErrorStatement);
                        else GoToNewAutoState(ScrewState.HandshakeEarly_WaitAssemHandshakeOff);
                        #endregion HandshakeEarly
                        break;
                    case ScrewState.HandshakeEarly_WaitAssemHandshakeOff:
                        #region HandshakeEarly_WaitAssemHandshakeOff
                        if (communicationVar.HandshakeType == AssemHandshakeType.HandshakeOff)
                        {
                            communicationVar.IsHandshakeEarly = true;
                            GoToNewAutoState(ScrewState.GetScrewInfo);
                        }
                        else GoToNewAutoState(ScrewState.HandshakeEarly_WaitAssemHandshakeOff);
                        #endregion HandshakeEarly_WaitAssemHandshakeOff
                        break;
                }
            }
```

我想請你根據程式碼的功能，幫我用mermaid畫出以下狀態的流程圖:

```
public enum ScrewState
        {
            None,
            ///<summary>
            ///開線初始化
            ///</summary>
            Initial,
            /// <summary>
            /// 再次檢查Bit頭
            /// </summary>
            CheckBitAgain,
            ///<summary>
            ///初始化檢查
            ///</summary>
            InitialCheck,
            ///<summary>
            ///產品開始鎖附
            ///</summary>
            ProduceRoundStartAndCheck,
            ///<summary>
            ///從Digital Twin取得資訊
            ///</summary>
            GetInfoFromDT,
            ///<summary>
            ///放回起子頭(到架子上)
            ///</summary>
            PutScrewHeadBack,
            PutScrewHeadBack_CpMove,
            PutScrewHeadBack_ChkShelfHasScrew,
            PutScrewHeadBack_ChkShelfHasScrewAgain,
            /// <summary>
            /// 移動到拍攝特定起子頭DataMatrix的拍照位
            /// </summary>
            MoveToSnapScrewHead,
            /// <summary>
            /// 確認架上起子頭(DataMatrix)是否符合
            /// </summary>
            ChkScrewHeadCode,
            ///<summary>
            ///從架上取得起子頭
            ///</summary>
            GetScrewHead,
            GetScrewHead_CpMove,
            GetScrewHead_ChkShelfNoScrew,
            GetScrewHead_ChgHeadFinish,
            ///<summary>
            ///預先取得螺絲
            ///</summary>
            PreSuctionScrew,
            ///<summary>
            ///移動到供料機安全位
            ///</summary>
            MoveToSafeFeeder,
            ///<summary>
            ///確認組裝機交握
            ///</summary>
            ChkHandshake,
            ///<summary>
            ///初始化螺絲鎖附資訊
            ///</summary>
            InitialScrewInfo,
            InitialScrewInfo_GetSfisProductType,
            InitialScrewInfo_ChkScrewHead,
            InitialScrewInfo_DropScrew,
            ///<summary>
            ///切換起子控制器參數
            ///</summary>
            ChgScrewDriverParam,
            ///<summary>
            ///取得(單顆螺絲)鎖附資訊
            ///</summary>
            GetScrewInfo,
            ///<summary>
            ///取得螺絲
            ///</summary>
            SuctionScrew,
            SuctionScrew_NozzleVacuum,
            ///// <summary>
            ///// 拍照動作功能切換
            ///// </summary>
            //ChangeSnapProcessMode,
            ///<summary>
            ///移到拍照位 [工作區移動-反轉]
            ///</summary>
            MoveToSnapPos,
            /// <summary>
            /// 吸嘴破真空檢測
            /// </summary>
            NozzleBrkVacuumCheck,
            /// <summary>
            /// 拍照及影像處理
            /// </summary>
            SnapAndImgProc,
            ///<summary>
            ///對位補償
            ///</summary>
            PosCompensation,
            /// <summary>
            /// 計算鎖附起始位
            /// </summary>
            CalculateScrewStartPos,
            ///<summary>
            ///移動到入牙位
            ///</summary>
            MoveToScrewStartPos,
            ///<summary>
            ///啟動鎖附(手臂移動到鎖附位)
            ///</summary>
            StartScrew,
            ///<summary>
            ///鎖附結束(取得鎖附結果, 關閉吸嘴)
            ///</summary>
            ScrewEnd,
            ScrewEnd_ChkNozzle,
            ///<summary>
            ///取得鎖附扭力/圈數
            ///</summary>
            ReadScrewResult,
            /// <summary>
            /// 判斷(單顆螺絲)鎖附結果
            /// </summary>
            ChkSingleScrewResult,
            /// <summary>
            /// 判斷鎖附流程
            /// </summary>
            ChkScrewProc,
            /// <summary>
            /// 產品鎖附結束
            /// </summary>
            ProduceRoundEnd,
            ProduceRoundEnd_WaitAssemHandshakeOff,
            ProduceRoundEnd_IsLastScrewOfProduce,
            ///// <summary>
            ///// 簡易拍照_移動
            ///// </summary>
            //SimplifiedSnap_Move,
            ///// <summary>
            ///// 簡易拍照_計算
            ///// </summary>
            //SimplifiedSnap_Calculate,
            ///// <summary>
            ///// 鎖附位自動補償
            ///// </summary>
            //AutoCompensation,
            /// <summary>
            /// 提前交握
            /// </summary>
            HandshakeEarly,
            HandshakeEarly_WaitAssemHandshakeOff,
            /// <summary>
            /// 其他非鎖螺絲行為(吸螺絲,拍照,鎖附)的流程
            /// </summary>
            OtherProcess,
        }
```