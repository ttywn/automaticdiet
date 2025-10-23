<template>
    <div class="index">
        <div class="header">
            <img src="../assets/gw.png" style="width: 115px; height: 40px; margin: 10px 20px 0 13px" />
            
            <!-- 左侧菜单 -->
            <div class="menu-left">
                <ul class="left-list">
                    <li :class="{ 'is-active': currentSubMenu === '/' }" class="left-item" @click="toggleEvent('/')">
                        <span class="gradient-text">实时巡视</span>
                    </li>
                    <li :class="{ 'is-active': currentSubMenu === '/result' }" class="left-item" @click="toggleEvent('/result')">
                        <span class="gradient-text">巡视结果</span>
                    </li>
                </ul>
            </div>
            
            <p class="title">东方电子四足机器人智能巡视系统</p>
            
            <!-- 右侧菜单 -->
            <div class="menu-right" style="position: relative; display: flex">
                <ul class="right-list">
                    <li :class="{ 'is-active-right': currentSubMenu === '/task' }" class="right-item" @click="toggleEvent('/task')">
                        <span class="gradient-text">巡视任务</span>
                    </li>
                    <li :class="{ 'is-active-right': currentSubMenu === '/point' }" class="right-item" @click="toggleEvent('/point')">
                        <span class="gradient-text">巡视点位</span>
                    </li>
                </ul>
            </div>
            
            <div class="operate">
                <img src="../assets/images/usero.png" />
                <p style="
            height: 19px;
            border-radius: 0px 0px 0px 0px;
            border: 1px solid #c3ddff;
            opacity: 0.33;
            width: 1px;
            margin: 0 15px;
          "></p>
                <img src="../assets/images/logout.png" />
            </div>
        </div>

        <!-- <img src="../assets/images/xian.png" style="width: 100%; position: absolute; top: 60px; left: 0" /> -->
        <!-- <ul class="submenu-list" v-show="subMenus.length > 0">
            <img src="../assets/images/left.png" style="width: 40px; height: 45px; position: relative; bottom: 8px" />
            <div class="overItem" ref="list" style="display: flex; width: 750px; overflow: hidden">
                <li :class="{ active: currentSubMenu == item.linkAddr }" @click="toggleEvent(item)" class="submenu-item"
                    v-for="(item, index) in subMenus" :key="index">
                    {{ item.menuName }}
                </li>
            </div>

            <img src="../assets/images/right.png" style="width: 40px; height: 45px; position: relative; bottom: 8px" />
        </ul> -->
        
        <div id="container" class="container">
            <!-- <div class="micro-title" style="margin-bottom: 10px">
                <img src="../assets/images/dot.png" />
                <span>机器人监控</span>
            </div> -->
            <el-row :gutter="10">
                <el-col :span="4" style="height: 100% !important;">
                    <div class="left">
                        <img src="../assets/images/2.png" style="width: 100%" />
                        <div class="jqr">
                            <img src="../assets/images/rot-bottom.png" style="width: 99.4%;" />
                            <div class="dog-animation-wrapper">
                                <img src="../assets/images/robot-dog.png" style="position: absolute;    width: 84%;    height: 60%;    left: 87%;"/>
                            </div>
                            <p class="robotName"> {{ robot_name }}</p>
                            <p class="status-online" v-if="rotOnlineState == 1">在线</p>
                            <p class="status-offline" v-if="rotOnlineState == 0">离线</p>
                        </div>
                        <ul class="status-info">
                            <li class="status-item">
                                <img src="../assets/images/5.png" />
                                <p class="name">任务执行状态</p>
                                <p class="value">
                                    {{ runStateTaskText() }} 
                                </p>
                            </li>
                            <li class="status-item">
                                <img src="../assets/images/6.png" />
                                <p class="name">巡视设备状态</p>

                                <p class="value">{{ runStateText }}</p>
                            </li>
                        </ul>
                        <div class="item">
                            <p class="name" style="width: 90px;">任务执行：</p>
                            <p class="value task-name" :title="taskName" ref="taskNameContainer">
                                <span class="scroll-text" :class="{ 'animate-scroll': isTextOverflow }" ref="taskNameText">{{ taskName }}</span>
                            </p>
                        </div>
                        <div class="item">
                            <p class="name" style="width: 90px;">机器人编码:</p>
                            <p class="value"> {{ robot_code }}</p>
                        </div>
                        <div class="item">
                            <p class="name" style="width: 90px;">剩余电量：</p>
                            <p class="value">{{battery_value || '0'}}%</p>
                        </div>
                        <div class="item">
                            <p class="name"  style="width: 90px;">电机温度：</p>
                            <p class="value">{{motor_temp || '0'}}℃</p>
                        </div>
                        <div class="title-bar-container" style="position: relative; margin-top: 15px;">
                            <img src="../assets/images/title-bar.png" style="width: 100%" />
                            <span class="title-text" 
                                style="position: absolute; 
                                top: 45%; left: 32%; 
                                transform: translate(-50%, -50%); 
                                color: #ffffff;  font-size: 15px; font-style: italic; font-weight: bold; text-shadow: 0px 0px 4px rgba(0,0,0,0.5);">
                                巡视任务总览</span>
                        </div>
                        <div class="data-info">
                            <div class="task-progress">
                                <div class="progress-item">
                                    <p class="progress-label">开始时间:</p>
                                    <p class="progress-value">{{ startTime || '- -' }}</p>
                                </div>
                                <div class="progress-item">
                                    <p class="progress-label">结束时间:</p>
                                    <p class="progress-value">{{ endTime || '- -' }}</p>
                                </div>
                                <div class="progress-label-container">
                                    <p class="progress-label">任务进度:</p>
                                </div>
                                <div class="progress-bar-row">
                                    <div class="progress-bar">
                                        <div class="progress-inner" :style="{ width: (taskProgress || '0') + '%' }"></div>
                                    </div>
                                    <p class="progress-percent">{{ taskProgress || '0' }}%</p>
                                </div>
                            </div>
                            
                            <div class="patrol-stats">
                                <div class="stats-row">
                                    <div class="stats-item">
                                        <div class="stats-icon total">
                                            <img src="../assets/images/task/icon1.png" />
                                        </div>
                                        <div class="stats-content">
                                            <p class="stats-label">总点数</p>
                                            <p class="stats-value">{{ allPointCnt || '0' }}</p>
                                        </div>
                                    </div>
                                    <div class="stats-item">
                                        <div class="stats-icon waiting">
                                            <img src="../assets/images/task/icon2.png" />
                                        </div>
                                        <div class="stats-content">
                                            <p class="stats-label">待巡检</p>
                                            <p class="stats-value">{{ unFinishedPointCnt || '0' }}</p>
                                        </div>
                                    </div>
                                    <div class="stats-item">
                                        <div class="stats-icon normal">
                                            <img src="../assets/images/task/icon3.png" />
                                        </div>
                                        <div class="stats-content">
                                            <p class="stats-label">正常</p>
                                            <p class="stats-value">{{ normalPointCnt || '0' }}</p>
                                        </div>
                                    </div>
                                </div>
                                <div class="stats-row">
                                    <div class="stats-item">
                                        <div class="stats-icon failed">
                                            <img src="../assets/images/task/icon5.png" />
                                        </div>
                                        <div class="stats-content">
                                            <p class="stats-label">失败</p>
                                            <p class="stats-value">{{ failPointCnt || 0 }}</p>
                                        </div>
                                    </div>
                                    <div class="stats-item">
                                        <div class="stats-icon exception">
                                            <img src="../assets/images/task/icon4.png" />
                                        </div>
                                        <div class="stats-content">
                                            <p class="stats-label">异常</p>
                                            <p class="stats-value">{{ exceptionPointCnt || '0' }}</p>
                                        </div>
                                    </div>
                                    <div class="stats-item">
                                        <div class="stats-icon warning">
                                            <img src="../assets/images/task/icon6.png" />
                                        </div>
                                        <div class="stats-content">
                                            <p class="stats-label">告警</p>
                                            <p class="stats-value">{{ warnPointCnt || '0' }}</p>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </el-col>
                <el-col :span="15" style="height: 100%">
                    <div class="center1">
                        <div class="center-header">
                            <div class="title-bar-container" style="position: relative;">
                            <span class="inner-title" style="position: absolute; margin-top: 8px; left: 4%;  z-index: 10;">控制台</span>
                        </div>
                                    <div class="view-toggle">
                                        
                                        <div class="toggle-btn" :class="{ active: currentView === 'video' }"
                                            @click="switchView('video')">
                                            <div style="width: 15px; height: 15px; overflow: hidden; display: inline-block;">
                                                <img src="../assets/images/light-icon.png" style="position: relative; left: 45%; top: 50%; transform: translate(-50%, -50%); max-width: none; max-height: none;"/>
                                            </div>
                                            <span style="margin-left: 5px;">视频监控</span>
                                        </div>
                                        <div class="toggle-btn" :class="{ active: currentView === 'map' }"
                                            @click="switchView('map')">
                                            <div style="width: 15px; height: 15px; overflow: hidden; display: inline-block;">
                                                <img src="../assets/images/map-icon.png" style="position: relative; left: 50%; top: 50%; transform: translate(-50%, -50%); max-width: none; max-height: none;"/>
                                            </div>
                                            <span style="margin-left: 5px;">点位地图</span>
                                        </div>
                                    </div>
                        </div>

                        <div class="video-container" v-show="currentView === 'video'">
                            <real-play-vue class="real-play" ref="realPlay" :playState="playState" :btnShow="false"
                                :winCount="winNum_play" :curWinCount="curWinNum_play" :curRowCls="curVideoRowCls_play"
                                @change-win-num="changeWinNumFunc" @getWin="getWin" @closeAllVideo="closeAllVideo"
                                @change-win-zoom="updateData"></real-play-vue>
                            <realPlayVue1 class="real-play" ref="realPlay2" :playState="playState" :btnShow="false"
                                :winCount="winNum_play" :curWinCount="curWinNum_play" :curRowCls="curVideoRowCls_play"
                                @change-win-num="changeWinNumFunc" @getWin="getWin" @closeAllVideo="closeAllVideo"
                                @change-win-zoom="updateData"></realPlayVue1>
                            <!-- <real-play-vue class="real-play" ref="realPlay2" :playState="playState" :btnShow="false" :winCount="winNum_play" :curWinCount="curWinNum_play" 
                            :curRowCls="curVideoRowCls_play" @change-win-num="changeWinNumFunc" @getWin="getWin" @closeAllVideo="closeAllVideo" @change-win-zoom="updateData"></real-play-vue> -->
                        </div>
                        <!-- 点位地图 -->
                        <div class="map-container" v-if="currentView === 'map'">
                            <div class="map-placeholder" ref="mapContainer" @wheel.prevent="handleWheel"
                                @mousedown="startDrag" @mousemove="onDrag" @mouseup="stopDrag" @mouseleave="stopDrag"
                                @dragstart.prevent>
                                <div class="map-content" :style="{
                                    transform: `translate(${translateX}px, ${translateY}px) scale(${scale})`,
                                    transformOrigin: '0 0'
                                }">
                                    <el-image style="width: 815px; height:416px;position :relative;  "
                                        :src="'/dev-api' + mapFilePathUrl" @load="handleImageLoad"
                                        @error="handleImageError" draggable="false">
                                    </el-image>
                                    <div v-if="coordinatePixel && scaleRatioX && scaleRatioY" class="robot-marker"
                                        :style="{
                                            left: scaledX + 'px',
                                            top: scaledY + 'px'
                                        }">
                                        <img src="../assets/images/rotpos.png" style="width: 60px; height: 60px;"
                                            draggable="false" />
                                    </div>
                                </div>
                                <el-button 
                                    type="primary" 
                                    icon="el-icon-upload2"
                                    class="map-update-btn"
                                    @click="updateMap"
                                    size="small">
                                    地图上传
                                </el-button>
                            </div>
                        </div>
                    </div>
                    
                    <!-- 美化标签页样式 -->
                    <el-tabs v-model="activeTab" @tab-click="handleTabClick" class="custom-tabs">
                        <el-tab-pane label="巡检点位" name="points"></el-tab-pane>
                        <el-tab-pane label="告警信息" name="alarms"></el-tab-pane>
                    </el-tabs>
                    
                    <el-table height="280px" :data="isShowAlarm ? alarmTableData : tableData" :row-style="{ height: '17px' }" stripe
                        style="margin-top: 5px" :cell-style="{ 'text-align': 'center' }"
                        :header-cell-style="{ 'text-align': 'center', 'padding': '4px 0' }"
                        @sort-change="handleSortChange" row-key="id">
                        <!-- 添加空状态配置 -->
                        <template slot="empty">
                          <div style="height: 250px; display: flex; align-items: center; justify-content: center;">
                            暂无数据
                          </div>
                        </template>
                        
                        <!-- 巡检点位表格列 -->
                        <template v-if="!isShowAlarm">
                            <el-table-column type="index" label="序号" width="60" align="center"></el-table-column>
                            <el-table-column prop="pointName" label="点位名称" width="240"
                                show-overflow-tooltip>
                            </el-table-column>
                            <el-table-column prop="runTime" width="180" label="巡视时间"></el-table-column>
                            <!-- <el-table-column width="140" prop="pointVal" label="分析结果"></el-table-column> -->
                            <el-table-column prop="pointValUnit" width="140" label="分析结果"></el-table-column>
                            <el-table-column prop="conclusion" label="巡视结论" width="140"></el-table-column>
                            <el-table-column width="100" prop="isAlarm" :formatter="formatValid2"
                                label="是否告警"></el-table-column>
                            <!-- <el-table-column prop="patroldeviceName" label="巡视设备" width="140"></el-table-column> -->
                            <el-table-column label="抓拍图" align="center" prop="filePathUrl">
                                <template slot-scope="scope">
                                    <el-image style="width: 65px; height: 25px" :src="'/dev-api' + scope.row.filePathUrl"
                                        :preview-src-list="['/dev-api' + scope.row.filePathUrl]">
                                    </el-image>
                                </template>
                            </el-table-column>
                            <el-table-column label="分析图" align="center" prop="recgFilePathUrl" width="140">
                                <template slot-scope="scope">
                                    <el-image style="width: 65px; height: 25px"
                                        :src="'/dev-api' + scope.row.recgFilePathUrl"
                                        :preview-src-list="['/dev-api' + scope.row.recgFilePathUrl]">
                                    </el-image>
                                </template>
                            </el-table-column>
                        </template>
                        
                        <!-- 告警信息表格列 -->
                        <template v-else>
                            <el-table-column type="index" label="序号" width="60" align="center"></el-table-column>
                            <el-table-column prop="pointName" label="点位名称" width="240"
                                show-overflow-tooltip>
                            </el-table-column>
                            <el-table-column prop="alarmTime" width="170" label="告警时间"></el-table-column>
                            <el-table-column prop="alarmTypeName" width="130" label="告警类型"></el-table-column>
                            <el-table-column prop="recognitionTypeName" width="160" label="识别类型"></el-table-column>
                            <el-table-column prop="alarmLevel" width="80" label="告警等级" :formatter="formatAlarmLevel"></el-table-column>
                            <!-- <el-table-column prop="valueUnit" width="140" label="分析结果"></el-table-column> -->
                            <!-- <el-table-column prop="patroldeviceName" width="140" label="巡视设备"></el-table-column> -->
                            <el-table-column prop="isConfirm" width="80" label="是否确认">
                                <template slot-scope="scope">
                                    {{ scope.row.isConfirm === 1 ? '已确认' : '未确认' }}
                                </template>
                            </el-table-column>
                            <el-table-column label="抓拍图" align="center" prop="filePathUrl">
                                <template slot-scope="scope">
                                    <el-image style="width: 65px; height: 25px" :src="'/dev-api' + scope.row.filePathUrl"
                                        :preview-src-list="['/dev-api' + scope.row.filePathUrl]">
                                    </el-image>
                                </template>
                            </el-table-column>
                            <el-table-column label="分析图" align="center" prop="recgFilePathUrl" width="140">
                                <template slot-scope="scope">
                                    <el-image style="width: 65px; height: 25px"
                                        :src="'/dev-api' + scope.row.recgFilePathUrl"
                                        :preview-src-list="['/dev-api' + scope.row.recgFilePathUrl]">
                                    </el-image>
                                </template>
                            </el-table-column>
                        </template>
                    </el-table>
                </el-col>
                <el-col :span="5" style="height: 100%">
                    <div class="right">
                        <div class="micro-title">
                            <img src="../assets/images/dot.png" />
                            <span class="inner-title">机器人控制</span>
                        </div>
                        <div class="operate-wrapper">
                            <div class="headtitle">
                                <p class="title1">控制模式</p>
                            </div>
                            <div class="control-btn">
                                <p class="start" @click="showTaskDialog">任务启动</p>
                                <p class="pause" @click="controlTask('PAUSE')">任务暂停</p>
                                <p class="restore" @click="controlTask('RESUME')">任务恢复</p>
                                <p class="stop" @click="controlTask('STOP')">任务停止</p>
                            </div>
                            <div class="manual-control">
                                <div class="pingtai">
                                    <img src="../assets/images/pingtai.png" />
                                    <p>平台控制</p>
                                </div>
                                <div class="shoudong">
                                    <img src="../assets/images/shoudong.png" />
                                    <p>手动控制</p>
                                </div>
                            </div>
                            <div class="headtitle" style="margin-top: 2vh">
                                <p class="title1">远程遥控</p>
                            </div>
                            <div class="tab-control">
                                <p :class="{ activeTab: currentTab === 1 }" @click="changeTab(1)">
                                    本体控制
                                </p>
                                <p :class="{ activeTab: currentTab === 2 }" @click="changeTab(2)">
                                    云台控制
                                </p>
                            </div>
                            <div class="control-panel" v-if="currentTab === 1">
                                <div class="sector">
                                    <div id="btn-1" class="box s1" @click="controlDog('w', 1)">
                                        <div class="df1560-arrow">
                                            <img src="../assets/images/up.png" style="width: 10px; height: 10px" />
                                        </div>
                                    </div>
                                    <div id="btn-2" class="box s2" @click="controlDog('q', 1)">
                                        <div class="df1560-arrow">
                                            <img src="../assets/images/up.png" style="width: 10px; height: 10px" />
                                        </div>
                                    </div>
                                    <div id="btn-2" class="box s3" @click="controlDog('s', 1)">
                                        <div class="df1560-arrow">
                                            <img src="../assets/images/up.png" style="width: 10px; height: 10px" />
                                        </div>
                                    </div>
                                    <div id="btn-2" class="box s4" @click="controlDog('e', 1)">
                                        <div class="df1560-arrow">
                                            <img src="../assets/images/up.png" style="width: 10px; height: 10px" />
                                        </div>
                                    </div>
                                    <div class="center" id="button-2-11"></div>
                                </div>
                                <div class="button-bar">
                                    <div>
                                        <p class="button-1 left1" @click="controlDog('1', 1)">
                                            行走步态
                                        </p>
                                        <p class="button-1 right1" @click="controlDog('2', 1)">
                                            小跑步态
                                        </p>
                                    </div>
                                    <div>
                                        <p class="button-1 left1" @click="controlDog('a', 1)">左移</p>
                                        <p class="button-1 right1" @click="controlDog('d', 1)">右移</p>
                                    </div>
                                    <div>
                                        <p class="button-1 left1" @click="controlDog('3', 1)">
                                            上楼步态
                                        </p>
                                        <p class="button-1 right1" @click="controlDog('4', 1)">
                                            下楼步态
                                        </p>
                                    </div>
                                </div>
                            </div>
                            <div class="manual-control" v-if="currentTab === 1">
                                <div class="pingtai" @click="controlDog('f', 1)">
                                    <img src="../assets/images/zhanli.png" />
                                    <p>站立</p>
                                </div>
                                <div class="shoudong" @click="controlDog('g', 1)">
                                    <img src="../assets/images/paxia.png" />
                                    <p>趴下</p>
                                </div>
                            </div>
                            <div class="control-panel" style="display: flex" v-if="currentTab === 2">
                                <div class="sector" style="left: 35%">
                                    <div id="btn-1" class="box s1" @click="controlDog('w', 2)">
                                        <div class="df1560-arrow">
                                            <img src="../assets/images/up.png" style="width: 10px; height: 10px" />
                                        </div>
                                    </div>
                                    <div id="btn-2" class="box s2" @click="controlDog('a', 2)">
                                        <div class="df1560-arrow">
                                            <img src="../assets/images/up.png" style="width: 10px; height: 10px" />
                                        </div>
                                    </div>
                                    <div id="btn-2" class="box s3" @click="controlDog('s', 2)">
                                        <div class="df1560-arrow">
                                            <img src="../assets/images/up.png" style="width: 10px; height: 10px" />
                                        </div>
                                    </div>
                                    <div id="btn-2" class="box s4" @click="controlDog('d', 2)">
                                        <div class="df1560-arrow">
                                            <img src="../assets/images/up.png" style="width: 10px; height: 10px" />
                                        </div>
                                    </div>
                                    <div class="center" id="button-2-11">
                                       
                                    </div>
                                </div>
                                <div class="operate-btn" style="
                    position: absolute;
                    display: flex;
                    flex-direction: column;
                    left: 70%;
                    top: 50%;
                    transform: translateY(-50%);
                  ">
                                    <img src="../assets/images/add.png" style="margin-bottom: 20px; filter: drop-shadow(0px 0px 3px rgba(73, 189, 255, 0.8));"
                                        @click="controlDog('z', 2)" />
                                    <img src="../assets/images/decrease.png" style="filter: drop-shadow(0px 0px 3px rgba(73, 189, 255, 0.8));"
                                        @click="controlDog('c', 2)" />
                                </div>
                            </div>
                            <div class="block" v-if="currentTab == 2" style="display: flex; align-items: center">
                                <span class="demonstration" style="color: #fff; text-shadow: 0px 0px 4px rgba(255, 255, 255, 0.6);">速度：</span>
                                <el-slider v-model="value1" style="width: 80%"></el-slider>
                            </div>
                            <div class="headtitle" style="margin-top: 2vh">
                                <p class="title1">建图扫点</p>
                            </div>
                            <div class="manual-control">
                                <div class="pingtai">
                                    <img src="../assets/images/start.png" style="height: 11px; filter: drop-shadow(0px 0px 3px rgba(73, 189, 255, 0.8));" />
                                    <p @click="controlDog('w', 3)">开始建图</p>
                                </div>
                                <div class="shoudong">
                                    <img src="../assets/images/end.png" style="height: 11px; filter: drop-shadow(0px 0px 3px rgba(73, 189, 255, 0.8));" />
                                    <p @click="controlDog('e', 3)">结束建图</p>
                                </div>
                            </div>
                            <div class="control-btn">
                                <p class="start" @click="controlDog('z', 3)">定位初始化</p>
                                <p class="pause" @click="addNavigationPoint">新建导航点</p>
                                <p class="stop" @click="handleSavePos">预置位保存</p>
                                <!-- <p class="pause" @click="addNode">新建导航点</p>
                                <p class="stop" @click="controlDog('p', 2)">预置位保存</p> -->
                            </div>
                            <div class="control-btn1">
                                <p class="start" @click="controlDog('c', 3)">保存点信息</p>
                                <p class="pause" @click="controlDog('q', 3)">关闭所有节点</p>
                            </div>
                        </div>
                    </div>
                </el-col>
                <!-- 新增纠偏任务弹窗 -->
                <el-dialog :title="title" :visible.sync="open1" width="58%" top="9vh">
                    <div class="plan-add" style="height: 660px">
                        <el-row :gutter="10" style="height: 100%">
                            <el-col :span="35" style="height: 100%;width: 100%;">
                                <div class="left-content">
                                    <div class="header">
                                        <img src="@/assets/header.png" style="
                                           width: 26px;
                                           height: 23px;
                                           position: relative;
                                           top: 5px;
                                    " />
                                        <span>机器狗点位配置基本信息</span>
                                    </div>
                                    <el-form ref="form" :model="form" label-suffix="：" label-width="130px"
                                        class="form-1" :inline="true" style="margin-top: 30px; color:#ffffff;">
                                        <el-form-item label="变电站" style="color: white;">
                                            <el-input v-model="robotDogData.subName" placeholder="变电站名称"
                                                style="width: 350px" readonly=""></el-input>
                                        </el-form-item>
                                        <el-form-item label="机器狗预置位号" style="color: white;">
                                            <el-input v-model="robotDogData.prestNum" placeholder="机器狗预置位号"
                                                style="width: 350px" readonly=""></el-input>
                                        </el-form-item>
                                    </el-form>
                                    <div style="margin-left: 80px;">
                                        <el-input v-model="filterText2" placeholder="请输入关键字进行过滤" clearable
                                            style="margin: 15px 0px 0px 51px; width: 840px;" @input="handleFilterInput">
                                            <i slot="prefix" class="el-input__icon el-icon-search"></i>
                                        </el-input>
                                        <el-tree :data="treeData2" ref="tree2" node-key="code" default-expand-all
                                            :check-strictly="true" :filter-node-method="filterNode2" :props="treeProps"
                                            :render-content="renderContent" v-model="defaultCheckedKeys"
                                            @node-click="handleNodeClick" style="
                  margin: 15px 0px 0px 51px;
                  max-height: 440px;
                  overflow-y: auto;
                  width: 840px;
                ">
                                        </el-tree>
                                    </div>
                                </div>
                            </el-col>
                        </el-row>
                    </div>
                    <span slot="footer" class="dialog-footer">
                        <el-button class="hover-effect" type="primary" @click="confirm()">确 定</el-button>
                        <el-button class="hover-effect" type="primary" @click="open1 = false">取 消</el-button>
                    </span>
                </el-dialog>
            </el-row>
            <!-- 任务对话框 -->
            <el-dialog title="任务启动" :visible.sync="taskDialogVisible" height="700px" width="80%" top="7vh"
                append-to-body>
                <el-card class="micro-card">
                    <el-form :model="queryParams" :inline="true" label-suffix=":" class="listForm">
                        <el-form-item label="方案名称">
                            <el-input v-model="queryParams.planName" placeholder="请输入方案名称"></el-input>
                        </el-form-item>
                        <el-form-item label="选择类型">
                            <el-select v-model="queryParams.taskType" placeholder="请选择巡视类型">
                                <el-option :value="null" label="全部"></el-option>
                                <el-option v-for="item in taskTypeOptions" :key="item.dictValue" :label="item.dictLabel"
                                    :value="item.dictValue"></el-option>
                            </el-select>
                        </el-form-item>
                        <el-form-item label="执行方式">
                            <el-select v-model="queryParams.executeType">
                                <el-option :value="null" label="全部"></el-option>
                                <el-option :value="2" label="定时执行"></el-option>
                                <el-option :value="3" label="周期执行"></el-option>
                            </el-select>
                        </el-form-item>
                        <el-form-item>
                            <el-button type="primary" icon="el-icon-search" @click="queryList()">查询</el-button>
                            <el-button @click="resetQuery" type="warning" icon="el-icon-refresh-right">重置</el-button>
                        </el-form-item>
                    </el-form>
                    <el-table :data="taskListData" :row-style="{ height: '43px' }" stripe ref="taskTableRef"
                        :cell-style="{ 'text-align': 'center' }" :header-cell-style="{ 'text-align': 'center' }">
                        <el-table-column type="index" width="50" label="序号">
                        </el-table-column>
                        <el-table-column prop="subName" label="变电站" width="150" show-overflow-tooltip>
                        </el-table-column>
                        <el-table-column prop="planName" label="巡视方案名称" show-overflow-tooltip>
                        </el-table-column>
                        <el-table-column prop="taskTypeName" label="巡视类型" show-overflow-tooltip>
                            <template slot-scope="scope">
                                {{ getTaskTypeName(scope.row.taskType) }}
                            </template>
                        </el-table-column>
                        <el-table-column prop="createSource" label="数据来源" show-overflow-tooltip>
                            <template slot-scope="scope">
                                {{ scope.row.createSource === 0 ? '本地创建' : '上级下发' }}
                            </template>
                        </el-table-column>
                        <el-table-column prop="executeType" label="执行方式" show-overflow-tooltip>
                            <template slot-scope="scope">
                                {{ scope.row.executeType === 1 ? '立即执行' : scope.row.executeType === 2 ? '定时执行' : '周期执行'
                                }}
                            </template>
                        </el-table-column>
                        <el-table-column prop="isenable" label="执行状态" show-overflow-tooltip>
                            <template slot-scope="scope">
                                <div style="display: flex; align-items: center; justify-content: center;">
                                    <el-switch v-model="scope.row.isenable" :active-value="0" :inactive-value="1"
                                        @change="handleStatusChange(scope.row)">
                                    </el-switch>
                                    <span :style="{
                                        marginLeft: '8px',
                                        fontWeight: 'bold',
                                        color: scope.row.isenable === 0 ? '#409EFF' : '#606266'
                                    }">
                                        {{ scope.row.isenable === 0 ? '启用' : '停用' }}
                                    </span>
                                </div>
                            </template>
                        </el-table-column>
                        <el-table-column prop="lastExecuteTime" label="最新执行时间" width="150" show-overflow-tooltip>
                        </el-table-column>
                        <el-table-column label="操作" align="center" width="200" class-name="small-padding fixed-width">
                            <template slot-scope="scope">
                                <div class="operate-btns">
                                    <div class="operate">
                                        <p class="operate-btn" style="width: 90px;" @click="handleExecute(scope.row)">
                                            立即执行</p>
                                    </div>
                                </div>
                            </template>
                        </el-table-column>
                    </el-table>
                    <el-pagination :page-size="queryParams.size" :current-page="queryParams.page"
                        style="text-align: right; margin-right: 20px; margin-top: 20px"
                        layout="sizes,total, prev, pager, next, jumper" background :page-sizes="[10, 20, 30, 50]"
                        @current-change="handleCurrentChange" @size-change="handleSizeChange"
                        :total="total"></el-pagination>
                </el-card>
            </el-dialog>
        </div>
    </div>
</template>

<script>
import realPlayVue from "@/components/Df1560Player/realPlay.vue";
import realPlayVue1 from "@/components/Df1560Player/realPlay1.vue";
import { controlParams } from "@/api/config";
import {
    addMapNode,
    bindNode,
    getDogInfo,
    getDogMapCoordinatePixel,
    savePos
} from "@/api/robotDog/robotDog";
import { getPoints } from "@/api/common/tree";
import { getHisPoints, getPointsPage } from "@/api/his/hisPoints";
import { getHisTasks } from "@/api/his/hisTask";
import { getRunningTask } from "@/api/his/hisTask";
import { getTaskList, updateTaskStatus, executeTask, getSubstationInfo } from "@/api/task"; // 添加getSubstationInfo导入
import { uniTaskPlan } from '@/api/task'
import { getDictByType } from '@/api/dict'
import { pauseTask, recoverTask, stopTask } from '@/api/taskService'
import { getAlarmListPage } from "@/api/his/hisPoints";

export default {
    components: {
        realPlayVue,
        realPlayVue1
    },
    data() {
        return {
            battery_value: null,
            coordinatePixel: null,
            run_state: null,
            motor_temp: 0,
            robot_code: 0,
            robot_name: "",
            mapFilePathUrl: "",
            rotOnlineState: null,
            playState: "realPlay",
            winNum_play: 1, //窗口数量，默认为4窗口
            curWinNum_play: 1, //当前的窗口数量
            curVideoRowCls_play: ["one-row"], //窗口布局样式
            picList: [],
            presetList: [], //预置位列表
            deviceName: "", //设备名称
            cameraCode: "",
            cameraDes: "",
            winInx: 0,
            winSelect: "",
            taskListData: [],
            tableData: [], // 初始化为空数组
            timer: null,
            currentSubMenu: "/",
            currentPath: "",
            leftMenus: [],
            rightMenus: [],
            hiddenMenus: [],
            menus: [],
            queryParams: {
                page: 1,
                size: 10,
                point_name: null,
                point_code: null,
                planName: null,
                taskType: null,
                executeType: null,
                planNo: "",
                priority: null,
                isenable: null,
                isaudit: null,
                createSource: null
            },
            titleWidth: 0,
            isSubmenuOpen: false,
            currentItem: null,
            microApp: null,
            treeData2: [],
            subMenus: [{
                menuName: "机器人监控",
                linkAddr: "/",
            },
            {
                menuName: "巡视结果",
                linkAddr: "/result",
            },
            {
                menuName: "巡视任务",
                linkAddr: "/task",
            },
            {
                menuName: "巡视点位",
                linkAddr: "/point",
            },
            ],
            currentTab: 1,
            value1: 5,
            open1: false,
            robotDogData: {
                prestNum: "",
                subCode: "",
            },
            currentView: 'video', // 添加当前视图状态
            scaleRatioX: 1,
            scaleRatioY: 1,
            originalImageWidth: 0,
            originalImageHeight: 0,
            scaledX: 0,
            scaledY: 0,
            pathPoints: [], // 存储路径点位数据
            pathCanvas: null, // 用于绘制路径的canvas元素
            taskPatrolledId: null,
            startTime: null,
            taskProgress: null,
            allPointCnt: null,
            failPointCnt: null,
            normalPointCnt: null,
            exceptionPointCnt: null,
            warnPointCnt: null,
            unFinishedPointCnt: null,
            filterText2: '',
            defaultCheckedKeys: [],
            preloadedImage: null,
            selectedNode: null,
            taskName: null,
            endTime: null,
            taskDialogVisible: false,
            taskTypeOptions: [], // 添加 taskTypeOptions 数组
            total: 0,
            updateTimer: null,
            imageRetryCount: 0,
            maxRetries: 3,
            translateX: 170,
            translateY: 0,
            scale: 1,
            isDragging: false,
            startX: 0,
            startY: 0,
            isDrawingPath: false,
            drawPathTimer: null,
            tableLoading: false,
            isShowAlarm: false,
            alarmTableData: [],
            alarmQueryParams: {
                page: 1,
                size: 10,
                taskPatrolledId: '',
                alarmLevel: null,
                alarmType: null,
                isConfirm: null,
                confirmResult: null,
                alarmTimeStart: '',
                alarmTimeEnd: ''
            },
            activeTab: 'points',
            isTextOverflow: false, // 添加文本是否溢出的状态
        };
    },
    watch: {
        scaledX(newVal) {
            console.log('scaledX', newVal);
        },
        scaledY(newVal) {
            console.log('scaledY', newVal);
        },
        currentTab(newVal) {
            console.log("当前选中的 Tab:", newVal);
        },
        checked() {
            if (!this.checked) {
                this.$refs.tree2.setCheckedKeys([]);
            } else {
                const allKeys = this.getAllKeys(this.treeData2);
                this.$refs.tree2.setCheckedKeys(allKeys);
            }
        },
        // 监听表格数据变化
        tableData: {
            handler(newVal) {
                console.log('表格数据已更新，当前数据条数:', newVal.length);
            },
            deep: true
        },
        // 监听任务ID变化
        taskPatrolledId(newVal, oldVal) {
            if (newVal && newVal !== oldVal) {
                console.log('任务ID已更新，重新获取点位数据');
                this.updatePointsData();
            }
        },
        // 监听taskName变化，检测是否溢出
        taskName() {
            this.$nextTick(() => {
                this.checkTextOverflow();
            });
        }
    },
    methods: {
        // 检测任务名称文本是否溢出
        checkTextOverflow() {
            if (!this.$refs.taskNameContainer || !this.$refs.taskNameText) return;
            
            const container = this.$refs.taskNameContainer;
            const textSpan = this.$refs.taskNameText;
            
            this.isTextOverflow = textSpan.offsetWidth > container.offsetWidth;
        },
        formatValid1(row) {
            switch (row.valid) {
                case 0:
                    return '失败(无法识别)';
                case 1:
                    return '识别成功';
                case 2:
                    return '识别异常';
                default:
                    return '未知';
            }
        },
        formatValid2(row) {
            switch (row.isAlarm) {
                case 0:
                    return '否';
                case 1:
                    return '是';
                default:
                    return '未知';
            }
        },
        formatValid3(row) {
            switch (row.valid) {
                case 1:
                    return '摄像机';
                case 2:
                    return '机器人';
                default:
                    return '未知';
            }
        },
        fetchData() {
            getRunningTask().then((response) => {
                if (response.code === 0 && response.data) {
                    this.runStateTask = response.data.runState;
                    console.log('ResrunStateTask', this.runStateTask);
                    this.taskName = response.data.taskName;
                    this.taskPatrolledId = response.data.taskPatrolledId;
                    // 更新任务相关数据
                    this.startTime = response.data.startTime;
                    this.endTime = response.data.endTime;
                    this.taskProgress = response.data.taskProgress;
                    this.allPointCnt = response.data.allPointCnt;
                    this.failPointCnt = response.data.failPointCnt;
                    this.normalPointCnt = response.data.normalPointCnt;
                    this.exceptionPointCnt = response.data.exceptionPointCnt;
                    this.warnPointCnt = response.data.warnPointCnt;
                    this.unFinishedPointCnt = response.data.unFinishedPointCnt;

                    if (this.taskPatrolledId) {
                        // 只有在有taskPatrolledId时才获取点位结果
                        this.updatePointsData();
                    } else {
                        // 如果没有任务ID，清空表格数据
                        this.tableData = [];
                    }
                }
            });
        },

        // 单独提取获取点位数据的方法
        updatePointsData() {
            this.tableLoading = true;
            getPointsPage({
                page: 1,
                size: 10,
                isFinished: 1,
                isFinishedCapture: 1,
                taskPatrolledId: this.taskPatrolledId
            }).then((pointsResponse) => {
                if (pointsResponse.code === 0) {
                    // 使用新数组替换，确保视图更新
                    this.tableData = [...pointsResponse.data.list];
                    console.log('表格数据已更新，共', this.tableData.length, '条记录');
                }
            }).catch(err => {
                console.error('获取点位数据失败:', err);
            }).finally(() => {
                this.tableLoading = false;
            });
        },
        getDog() {
            getDogInfo({ isFinished: 1 })
                .then((response) => {
                    this.battery_value = response.data.batteryLeft;
                    this.motor_temp = response.data.motorTemp;
                    this.robot_code = response.data.robotCode;
                    this.robot_name = response.data.robotName;
                    this.run_state = response.data.runState;
                    
                    // 检查地图是否变化，需要重绘
                    const newMapPath = response.data.filePathUrl;
                    const mapChanged = this.mapFilePathUrl !== newMapPath;
                    this.mapFilePathUrl = newMapPath;
                    this.rotOnlineState = response.data.onlineState;

                    // 更新坐标并重新计算位置
                    const newCoordinatePixel = response.data.coordinatePixel;
                    const coordinateChanged = this.coordinatePixel !== newCoordinatePixel;
                    
                    if (coordinateChanged) {
                        this.coordinatePixel = newCoordinatePixel;
                        if (this.scaleRatioX && this.scaleRatioY && this.coordinatePixel) {
                            const [x, y] = this.coordinatePixel.split(',');
                            this.scaledX = x * this.scaleRatioX;
                            this.scaledY = y * this.scaleRatioY;
                        }
                    }
                    
                    // 如果地图或坐标发生变化，且当前是地图视图，则重新绘制路径
                    if ((mapChanged || coordinateChanged) && this.currentView === 'map') {
                        // 如果地图变化，等待图片加载完成后绘制，否则直接绘制
                        if (mapChanged) {
                            this.preloadMapImage();
                        } else {
                            this.$nextTick(() => {
                                this.drawPath();
                            });
                        }
                    }
                })
                .catch((err) => {
                    console.error('获取数据失败:', err);
                });
        },
        locate(item) {
            if (item.cameraCode !== this.historyInfo.cameraCode) {
                this.$message({
                    type: "warning",
                    message: "当时摄像机不一致，无法操作",
                });
                return;
            }
            if (item.presetNo !== this.historyInfo.presetNo) {
                this.$message({
                    type: "warning",
                    message: "当时摄像机预置位不一致，无法操作",
                });
                return;
            }
            this.$refs.realPlay.sendPreset(
                this.historyInfo.cameraCode,
                "12",
                this.historyInfo.presetNo + "",
                "预置位:" + this.historyInfo.cameraDes
            );
        },
        locateCamera() {
            this.$refs.realPlay.sendPreset(
                this.historyInfo.cameraCode,
                "12",
                this.historyInfo.presetNo + "",
                "预置位:" + this.historyInfo.cameraDes
            );
        },
        resetLocate() {
            this.$refs.realPlay.sendPreset(
                this.historyInfo.cameraCode,
                "13",
                this.historyInfo.presetNo + "",
                "预置位:" + this.historyInfo.cameraDes
            );
        },
        adjust(item) {
            if (item.cameraCode !== this.historyInfo.cameraCode) {
                this.$message({
                    type: "warning",
                    message: "当时摄像机不一致，无法操作",
                });
                return;
            }
            if (item.presetNo !== this.historyInfo.presetNo) {
                this.$message({
                    type: "warning",
                    message: "当时摄像机预置位不一致，无法操作",
                });
                return;
            }
            getVideo3DParams({ id: item.latestResult.hisPointId }).then((res) => {
                this.$refs.realPlay.send1("win1", 6, {
                    width: res.data.Ctl_param1,
                    height: res.data.Ctl_param2,
                    p1: res.data.Ctl_param3,
                    p2: res.data.Ctl_param4,
                    p3: res.data.Ctl_param5,
                    p4: res.data.Ctl_param6,
                });
            });
        },
        go() {
            this.$router.push("/manage/realTime");
        },
        /**
         * * 改变录像回放的窗口数量
         */
        changeWinNumFunc(winNum, curWinNum, curVideoRowCls, state) {
            if (state == "realPlay") {
                this.winNum_play = winNum;
                this.curWinNum_play = curWinNum;
                this.curVideoRowCls_play = curVideoRowCls;
            }
        },

        //双击放大窗口改变参数
        updateData(value1, value2, state) {
            if (state == "realPlay") {
                this.winNum_play = value1;
                this.curVideoRowCls_play = [value2];
            }
        },

        getWin(param) {
            this.winInx = param;
            var instanceArr = this.$refs.realPlay._videoObjHash.getValues();
            for (let i = 0; i < instanceArr.length; i++) {
                if (this.winInx + 1 == instanceArr[i]._videoId.substr(5)) {
                    this.cameraCode = instanceArr[i]._cameraid;
                    this.cameraDes = instanceArr[i]._camName;
                    this.deviceName = instanceArr[i]._camName;
                }
            }
            this.winSelect = this.$refs.realPlay.getWinNumByCameraId(this.cameraCode);
            presetList({ sysString: this.cameraCode }).then((res) => {
                this.presetList = res.rows;
            });
        },
        closeAllVideo() {
            this.presetList = [];
            this.deviceName = "";
        },
        handleCheckChange(checkedKeys, checkedNodes) {
            // 保证只选中一个节点
        },
        confirm() {
            if (!this.selectedNode) {
                this.$message({
                    type: "warning",
                    message: "请选择一个点位",
                });
                return;
            }
            bindNode({
                robotPos: this.robotDogData.prestNum,
                subCode: this.robotDogData.subCode,
                pointCode: this.selectedNode.code,
                robotCode: this.robot_code
            }).then((response) => {
                this.open1 = false;
                this.$message({
                    type: "success",
                    message: "配置成功",
                });
            });
        },
        toggleEvent(linkAddr) {
            this.currentSubMenu = linkAddr;
            this.$router.push(linkAddr);
        },
        changeTab(val) {
            this.currentTab = val;
            console.log(this.currentTab);
        },
        controlDog(key, type) {
            if (type == 1) {
                controlParams({
                    key: key,
                    type: type,
                }).then((res) => {
                    this.$modal.msgSuccess("下发指令成功");
                });
            } else {
                controlParams({
                    command: key,
                    type: type,
                }).then((res) => {
                    this.$modal.msgSuccess("下发指令成功");
                });
            }
        },
        // 新增点位
        
        cancel() {
            this.open1 = false;
            this.reset();
        },
        async fetchImportFileInfo(fileId) {
            try {
                const res = await this.$http.post('/dev-api/uniPointExcel/getExcel', { id: fileId });
                if (res.code === 0) {
                    this.importFileInfo = res.data;
                }
            } catch (e) {
                this.$message.error('获取文件信息失败');
            }
        },
        switchView(view) {
            if (this.currentView === view) return; // 避免重复切换
            
            this.currentView = view;
            if (view === 'map') {
                // 确保在DOM更新后重新绘制路径
                this.$nextTick(() => {
                    this.drawPath();
                });
            }
        },
        handleImageLoad(e) {
            const img = e.target;
            this.originalImageWidth = img.naturalWidth;
            this.originalImageHeight = img.naturalHeight;

            // 计算初始缩放比例
            this.scaleRatioX = 815 / this.originalImageWidth;
            this.scaleRatioY = 406 / this.originalImageHeight;

            // 重置缩放
            this.scale = 1;

            // 计算居中位置
            const containerWidth = this.$refs.mapContainer.clientWidth;
            const containerHeight = this.$refs.mapContainer.clientHeight;
            const imageWidth = 815; // 图片显示宽度
            const imageHeight = 406; // 图片显示高度

            // 计算居中需要的偏移量
            this.translateX = (containerWidth - imageWidth) / 2;
            this.translateY = (containerHeight - imageHeight) / 2;

            if (this.coordinatePixel) {
                const [x, y] = this.coordinatePixel.split(',');
                this.scaledX = x * this.scaleRatioX;
                this.scaledY = y * this.scaleRatioY;
            }

            // 先确保有路径数据，再重新绘制路径
            if (this.pathPoints.length === 0) {
                this.pathPoints = [{
                    coordinatePixel: '200,80,815,0'
                }, {
                    coordinatePixel: '135,123,0,0'
                }, {
                    coordinatePixel: '168,180,0,0'
                }, {
                    coordinatePixel: '147,160,0,0'
                }];
            }

            // 延迟执行绘制，确保DOM已经更新
            this.$nextTick(() => {
                this.drawPath();
            });
        },
        // 获取路径点位数据
        async getPathPoints() {
            try {
                const response = await getDogMapCoordinatePixel({});
                if (response.code === 0 && response.data && response.data.length > 0) {
                    // 更新数据后再绘制
                    this.pathPoints = response.data;
                    // 延迟执行绘制，确保DOM和数据已经更新
                    this.$nextTick(() => {
                        this.drawPath();
                    });
                }
            } catch (error) {
                console.error('获取路径点位数据失败:', error);
            }
        },
        // 绘制路径
        drawPath() {
            if (!this.pathPoints.length || !this.scaleRatioX || !this.scaleRatioY) return;
            
            // 防抖处理：取消之前的计时器
            if (this.drawPathTimer) {
                clearTimeout(this.drawPathTimer);
            }
            
            // 设置新的计时器，延迟执行实际绘制
            this.drawPathTimer = setTimeout(() => {
                this._drawPathImpl();
            }, 100);
        },

        // 实际执行绘制的内部方法
        _drawPathImpl() {
            // 如果正在绘制，直接返回，避免重复执行
            if (this.isDrawingPath || !this.pathPoints.length || !this.scaleRatioX || !this.scaleRatioY) return;
            
            // 设置绘制标志
            this.isDrawingPath = true;
            
            try {
                // 移除所有存在的路径canvas，而不仅是记录的最后一个
                const existingCanvases = document.querySelectorAll('.map-content canvas');
                existingCanvases.forEach(canvas => {
                    canvas.remove();
                });
                
                // 确保地图容器存在
                const mapContent = document.querySelector('.map-content');
                if (!mapContent) {
                    console.error('地图容器不存在，无法绘制路径');
                    return;
                }
                
                // 创建新的canvas
                this.pathCanvas = document.createElement('canvas');
                this.pathCanvas.style.position = 'absolute';
                this.pathCanvas.style.top = '0';
                this.pathCanvas.style.left = '0';
                this.pathCanvas.style.pointerEvents = 'none';
                this.pathCanvas.style.zIndex = '1';
                this.pathCanvas.className = 'path-canvas'; // 添加类名便于识别
                this.pathCanvas.width = 815;
                this.pathCanvas.height = 406;
                mapContent.appendChild(this.pathCanvas);
                
                const ctx = this.pathCanvas.getContext('2d');
                ctx.clearRect(0, 0, this.pathCanvas.width, this.pathCanvas.height);
                
                // 计算所有点的缩放后坐标
                const scaledPoints = this.pathPoints.map(point => {
                    const [x, y] = point.coordinatePixel.split(',');
                    return {
                        x: x * this.scaleRatioX,
                        y: y * this.scaleRatioY
                    };
                });
                
                // 创建渐变
                const gradient = ctx.createLinearGradient(
                    scaledPoints[0].x, scaledPoints[0].y,
                    scaledPoints[scaledPoints.length - 1].x, scaledPoints[scaledPoints.length - 1].y
                );
                gradient.addColorStop(0, '#1E3A8A'); // 深蓝
                gradient.addColorStop(1, '#60A5FA'); // 浅蓝
                
                // 路径粗细渐变（头粗尾细）
                const maxLineWidth = 8;
                const minLineWidth = 3;
                
                ctx.save();
                ctx.lineCap = 'round';
                ctx.lineJoin = 'round';
                ctx.strokeStyle = gradient;
                
                ctx.beginPath();
                scaledPoints.forEach((pt, idx) => {
                    if (idx === 0) {
                        ctx.moveTo(pt.x, pt.y);
                    } else {
                        // 动态设置线宽
                        ctx.lineWidth = maxLineWidth - (maxLineWidth - minLineWidth) * (idx / (scaledPoints.length - 1));
                        ctx.lineTo(pt.x, pt.y);
                        ctx.stroke();
                        ctx.beginPath();
                        ctx.moveTo(pt.x, pt.y);
                    }
                });
                ctx.restore();
                
                // 在每个点画圆圈
                scaledPoints.forEach(pt => {
                    ctx.beginPath();
                    ctx.arc(pt.x, pt.y, 6, 0, Math.PI * 2);
                    ctx.fillStyle = '#3B82F6'; // 蓝色
                    ctx.shadowColor = '#fff';
                    ctx.shadowBlur = 6;
                    ctx.fill();
                    ctx.shadowBlur = 0;
                    ctx.lineWidth = 2;
                    ctx.strokeStyle = '#fff';
                    ctx.stroke();
                });
            } catch (error) {
                console.error('绘制路径出错:', error);
            } finally {
                // 无论成功失败都重置绘制标志
                this.isDrawingPath = false;
            }
        },
        async addNavigationPoint() {
            this.open1 = true;
            this.title = "";
            this.pointName = "";
            try {
                const response = await this.$http.post('/partol/addNode', {});
                if (response.code === 0) {
                    this.robotDogData.prestNum = response.data.data;
                    this.robotDogData.subCode = response.data.subCode;
                    this.robotDogData.subName = response.data.subName;    
                   
                } else {
                    this.$message.error(response.msg || '新建导航点失败');
                }
            } catch (error) {
                console.error('新建导航点失败:', error);
            }
            try{
                 const pointsResponse = await getPoints({
                        subCode: this.robotDogData.subCode,
                    });
                    this.treeData2 = pointsResponse.data;
                    this.$refs.tree2.setCheckedKeys([]);
            } catch (error) {
                console.error('获取点位失败:', error);
            }
            
        },
        async handleSavePos() {
            try {
                const response = await savePos();
                if (response.code === 0) {
                    console.log("response", response);
                                  
                    console.log("this.robotDogData", this.robotDogData);
                    this.$message.success("预置位已保存");
                }
            } catch (error) {
                console.error('保存位置失败:', error);
            }
        },
        filterNode2(value, data) {
            if (!value) return true;
            return data.label.indexOf(value) !== -1;
        },
        handleFilterInput(value) {
            this.$refs.tree2.filter(value);
        },
        preloadMapImage() {
            if (this.mapFilePathUrl) {
                this.preloadedImage = new Image();
                this.preloadedImage.src = '/dev-api' + this.mapFilePathUrl;
            }
        },
        handleNodeClick(data, node) {
            if (data.nodeType === "point") {
                this.selectedNode = data;
                // 清除其他节点的选中状态
                this.$refs.tree2.setCurrentKey(data.code);
            }
        },
        runStateTaskText() {
            const stateMap = {
                1: '已执行',
                2: '正在执行',
                3: '暂停',
                4: '终止',
                5: '未执行'
            };
            return stateMap[this.runStateTask] || '未知';
        },
        showTaskDialog() {
            this.taskDialogVisible = true;
            this.queryList();
        },
        queryList() {
            getTaskList(this.queryParams).then(response => {
                this.taskListData = response.data.list;
                this.total = response.data.total;
            });
        },
        resetQuery() {
            this.queryParams = {
                page: 1,
                size: 10,
                planName: null,
                taskType: null,
                executeType: null
            };
            this.queryList();
        },
        handleStatusChange(row) {
            updateTaskStatus({
                id: row.id,
                isenable: row.isenable
            }).then(response => {
                this.$modal.msgSuccess("修改成功");
            });
        },
        handleUpdate(row) {
            // 处理详情查看
            console.log('查看详情', row);
        },
        handleExecute(row) {
            this.$confirm('确认要立即执行该巡视任务吗?', '提示', {
                confirmButtonText: '确定',
                cancelButtonText: '取消',
                cancelButtonClass: 'white-text-btn',
                type: 'warning'
            }).then(async () => {
                try {
                    const response = await uniTaskPlan.executeNow({
                        subCode: row.subCode,
                        planNo: row.planNo,
                        isenable: row.isenable,
                        isaudit: row.isaudit
                    });
                    if (response.code === 0) {
                        this.$message.success('任务已开始执行');
                    } else {
                        this.$message.error(response.msg || '执行失败');
                    }
                } catch (error) {
                    console.error('执行任务失败:', error);
                    this.$message.error('执行任务失败');
                }
            }).catch(() => {
                this.$message.info('已取消执行');
            });
        },

        handleCurrentChange(val) {
            this.queryParams.page = val;
            this.queryList();
        },
        handleSizeChange(val) {
            this.queryParams.size = val;
            this.queryList();
        },
        async loadTaskTypes() {
            try {
                const res = await getDictByType('task_type');
                if (res.code === 0 && Array.isArray(res.data)) {
                    this.taskTypeOptions = res.data;
                }
            } catch (error) {
                console.error('Failed to load task types:', error);
            }
        },
        // 控制任务
        async controlTask(action) {
            if (!this.taskPatrolledId) {
                this.$message.warning('当前没有正在执行的任务')
                return
            }

            try {
                let response
                switch (action) {
                    case 'PAUSE': // 暂停
                        response = await pauseTask(this.taskPatrolledId)
                        if (response.code === 0) {
                            this.$message.success('暂停任务成功')
                            this.fetchData() // 刷新任务状态
                        } else {
                            this.$message.error(response.msg || '暂停任务失败')
                        }
                        break
                    case 'RESUME': // 恢复
                        response = await recoverTask(this.taskPatrolledId)
                        if (response.code === 0) {
                            this.$message.success('恢复任务成功')
                            this.fetchData() // 刷新任务状态
                        } else {
                            this.$message.error(response.msg || '恢复任务失败')
                        }
                        break
                    case 'STOP': // 停止
                        response = await stopTask(this.taskPatrolledId)
                        if (response.code === 0) {
                            this.$message.success('终止任务成功')
                            this.fetchData() // 刷新任务状态
                        } else {
                            this.$message.error(response.msg || '终止任务失败')
                        }
                        break
                }
            } catch (error) {
                console.error('任务控制失败:', error)
                //    this.$message.error('任务控制失败')
            }
        },
        getTaskTypeName(taskType) {
            const type = this.taskTypeOptions.find(item => item.dictValue === taskType)
            return type ? type.dictLabel : '未知类型'
        },
        startPositionUpdate() {
            // 每3秒更新一次位置
            this.updateTimer = setInterval(() => {
                this.getDog();
            }, 3000);
        },
        stopPositionUpdate() {
            if (this.updateTimer) {
                clearInterval(this.updateTimer);
                this.updateTimer = null;
            }
        },
        handleImageError() {
            if (this.imageRetryCount < this.maxRetries) {
                this.imageRetryCount++;
                console.log(`Image load failed, retrying... (${this.imageRetryCount}/${this.maxRetries})`);
                // Force image reload by adding a timestamp to the URL
                this.mapFilePathUrl = this.mapFilePathUrl.split('?')[0] + '?t=' + new Date().getTime();
            } else {
                console.error('Image failed to load after maximum retries');
                this.$message.error('地图加载失败，请刷新页面重试');
            }
        },
        handleWheel(event) {
            event.preventDefault();
            const delta = event.deltaY * -0.001;
            const newScale = Math.min(Math.max(0.1, this.scale + delta), 5);

            // 计算鼠标位置相对于地图容器的偏移
            const rect = this.$refs.mapContainer.getBoundingClientRect();
            const mouseX = event.clientX - rect.left;
            const mouseY = event.clientY - rect.top;

            // 计算缩放中心点
            const scaleCenterX = (mouseX - this.translateX) / this.scale;
            const scaleCenterY = (mouseY - this.translateY) / this.scale;

            // 更新缩放和位置
            this.scale = newScale;
            this.translateX = mouseX - scaleCenterX * this.scale;
            this.translateY = mouseY - scaleCenterY * this.scale;
            
            // 缩放后重新绘制路径
            this.$nextTick(() => {
                this.drawPath();
            });
        },

        startDrag(event) {
            this.isDragging = true;
            this.startX = event.clientX;
            this.startY = event.clientY;
        },

        onDrag(event) {
            if (this.isDragging) {
                const deltaX = event.clientX - this.startX;
                const deltaY = event.clientY - this.startY;

                this.translateX += deltaX;
                this.translateY += deltaY;

                this.startX = event.clientX;
                this.startY = event.clientY;
            }
        },

        stopDrag() {
            this.isDragging = false;
        },
        updateMap() {
            // Create a file input element
            const input = document.createElement('input');
            input.type = 'file';
            input.accept = '.jpg,.png';
            
            // Handle file selection
            input.onchange = (e) => {
                const file = e.target.files[0];
                if (!file) return;
                
                // Check file type
                const fileType = file.name.split('.').pop().toLowerCase();
                if (!['jpg', 'png'].includes(fileType)) {
                    this.$message.error('请上传.jpg或.png格式的文件');
                    return;
                }
                
                // Create form data
                const formData = new FormData();
                formData.append('file', file);
                
                // Upload file
                this.$http.post('/dog/control/uploadRobotFile', formData, {
                    headers: {
                        'Content-Type': 'multipart/form-data'
                    }
                })
                // .then(response => {
                //     if (response.code === 0) {
                //         this.$message.success('地图上传成功');
                //         // Refresh the map
                //         this.getDog();
                //     } else {
                //         this.$message.error(response.msg || '地图上传失败');
                //     }
                // }).catch(error => {
                //     console.error('地图上传失败:', error);
                //     this.$message.error('地图上传失败');
                // });
            };
            
            // Trigger file selection
            input.click();
        },
        // 添加获取变电站信息的方法
        getSubstationData() {
            getSubstationInfo().then(response => {
                if (response.code === 0 && response.data) {
                    // 存储subCode到组件数据中
                    this.robotDogData.subCode = response.data.subCode;
                    console.log('获取到变电站subCode:', this.robotDogData.subCode);
                } else {
                    console.error('获取变电站信息失败:', response.msg);
                }
            }).catch(error => {
                console.error('获取变电站信息请求失败:', error);
            });
        },
        // 处理窗口大小改变
        handleResize() {
            if (this.currentView === 'map' && this.$refs.mapContainer) {
                // 重新计算居中位置
                const containerWidth = this.$refs.mapContainer.clientWidth;
                const containerHeight = this.$refs.mapContainer.clientHeight;
                const imageWidth = 815 * this.scale;
                const imageHeight = 406 * this.scale;

                this.translateX = (containerWidth - imageWidth) / 2;
                this.translateY = (containerHeight - imageHeight) / 2;
                
                // 大小改变后重新绘制路径
                this.$nextTick(() => {
                    this.drawPath();
                });
            }
        },
        handleSortChange(column) {
            console.log('排序变更:', column);
            // 如果需要，这里可以添加排序逻辑
        },
        // 切换表格视图
        toggleTableView(showAlarm) {
            this.isShowAlarm = showAlarm;
            if (this.isShowAlarm) {
                this.getAlarmList();
            }
        },
        
        // 获取告警列表数据
        getAlarmList() {
            const params = { ...this.alarmQueryParams };
            if (this.taskId) {
                params.taskPatrolledId = this.taskId;
            }
            this.tableLoading = true;
            getAlarmListPage(params).then(res => {
                this.tableLoading = false;
                if (res.code === 0) {
                    this.alarmTableData = res.data.list || [];
                } else {
                    this.$message.error(res.msg || '获取告警列表失败');
                }
            }).catch(error => {
                this.tableLoading = false;
                console.error('获取告警列表失败:', error);
                this.$message.error('获取告警列表失败');
            });
        },
        
        // 获取告警等级类型
        getAlarmLevelType(level) {
            switch (level) {
                case 1: return 'info';     // 预警
                case 2: return 'warning';  // 一般
                case 3: return 'danger';   // 严重
                case 4: return 'danger';   // 危急
                default: return 'info';
            }
        },
        
        // 获取告警等级名称
        getAlarmLevelName(level) {
            switch (level) {
                case 1: return '预警';
                case 2: return '一般';
                case 3: return '严重';
                case 4: return '危急';
                default: return '未知';
            }
        },
        // 添加格式化告警等级的方法
        formatAlarmLevel(row, column) {
            switch (row.alarmLevel) {
                case 1: return '预警';
                case 2: return '一般';
                case 3: return '严重';
                case 4: return '危急';
                default: return '未知';
            }
        },
        handleTabClick(tab) {
            const showAlarm = tab.name === 'alarms';
            this.isShowAlarm = showAlarm;
            if (showAlarm) {
                this.getAlarmList();
            }
        },
        // 渲染节点的内容，只有叶子节点才显示勾选框
        renderContent(h, { node, data }) {
            if (data.nodeType === "point") {
                return h('span', {
                    style: {
                        color: this.selectedNode && this.selectedNode.code === data.code ? '#409EFF' : '#fff'
                    }
                }, [
                    h('span', {
                        style: {
                            marginRight: '10px',
                            color: this.selectedNode && this.selectedNode.code === data.code ? '#409EFF' : '#fff'
                        }
                    }, '●'),
                    data.name
                ]);
            } else {
                return h('span', {}, data.name);
            }
        },
    },
    created() {
        this.fetchData();
        this.getDog();
        this.getPathPoints(); // 获取路径点位数据
        this.preloadMapImage();
        this.loadTaskTypes(); // 添加加载任务类型的调用
        this.getSubstationData(); // 获取变电站信息
        
        // 设置当前路由对应的菜单
        const path = this.$route.path;
        this.currentSubMenu = path === '/' ? '/' : path;
        
        // 设置轮询间隔
        this.intervalId = setInterval(() => {
            this.fetchData();
            
            // 如果正在查看地图视图，也更新路径数据
            if (this.currentView === 'map') {
                this.getPathPoints();
            }
        }, 5000); // 每5秒执行一次
        
        // 更新机器人位置信息
        this.startPositionUpdate();
        
        // 添加窗口大小改变的监听
        window.addEventListener('resize', this.handleResize);
    },
    beforeDestroy() {
        // 清除定时器，防止内存泄漏
        if (this.intervalId) {
            clearInterval(this.intervalId);
        }
        if (this.intervalId2) {
            clearInterval(this.intervalId2);
        }
        if (this.drawPathTimer) {
            clearTimeout(this.drawPathTimer);
        }
        this.stopPositionUpdate();
        
        // 移除窗口大小改变的监听
        window.removeEventListener('resize', this.handleResize);
        window.removeEventListener('resize', this.checkTextOverflow);
    },
    mounted() {
        setTimeout(() => {
            const camObj1 = {
                code: '270010001003042485',
                text: '机器狗可见光',
                typeCode: 1,
            }
            const camObj2 = {
                code: '270010001003042486',
                text: '机器狗红外',
                typeCode: 1,
            }
            this.$refs.realPlay.playVideoByCameraId(camObj1, "#video-content>li");
            this.$refs.realPlay2.playVideoByCameraId(camObj2, "#video-content>li");
            setTimeout(() => {
                this.$refs.realPlay.sendPreset(
                    this.historyInfo.cameraCode,
                    "12",
                    this.historyInfo.presetNo + "",
                    "预置位:" + this.historyInfo.cameraDes
                );
            }, 2000);
            
            // 检查文本是否溢出
            this.$nextTick(() => {
                this.checkTextOverflow();
            });
        }, 500);
        
        // 监听窗口大小变化重新检查文本溢出
        window.addEventListener('resize', this.checkTextOverflow);
    },
    computed: {
        runStateText() {
            const stateMap = {
                1: '空闲',
                2: '巡视',
                3: '充电',
                4: '检修'
            };
            return stateMap[this.run_state] || '未知';
        },

    },
};
</script>

<style lang="scss" scoped>
.el-row {
    height: calc(100% - 31px);
}

.container {
    height: calc(100% - 80px);
    margin-top: 10px;
    padding: 0 15px;



    .micro-title {
        display: flex;
        align-items: center;
        height: unset !important;

        .inner-title {
            font-family: PingFangSC-Regular;
            font-weight: 600;
            font-size: 16px;
            letter-spacing: 2px;
            font-style: normal;
            text-transform: none;
            background: linear-gradient(180deg, #ffffff 0%, #a3d5ff 98%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
    }

    .left {
        background: url("../assets/images/1.png") no-repeat;
        background-size: 100% 100%;
        padding: 13px;
        height: 100%;

        .jqr {
            position: relative;

            .robotName {
                position: absolute;
                top: 105px;
                left: 50%;
                font-family: PingFangSC-Regular;
                font-weight: 600;
                font-size: 16px;
                color: #ffffff;
                transform: translateX(-57%);
            }

            .status-online {
                position: absolute;
                width: 58px;
                height: 23px;
                background: rgba(0, 218, 71, 0.11);
                border-radius: 3px 3px 3px 3px;
                border: 1px solid rgba(0, 218, 71, 0.78);
                text-align: center;
                font-family: PingFangSC-Regular;
                font-weight: 500;
                font-size: 14px;
                color: #0fd850;
                right: 10px;
                top: 0px;
            }

            .status-offline {
                position: absolute;
                width: 58px;
                height: 23px;
                background: rgba(99, 0, 0, 0.11);
                border-radius: 3px 3px 3px 3px;
                border: 1px solid #760808;
                text-align: center;
                font-family: PingFangSC-Regular;
                font-weight: 550;
                font-size: 14px;
                color: #cc1010;
                right: 10px;
                top: 0px;
            }
        }

        .status-info {
            background: #021c4c;
            border-radius: 0px 0px 0px 0px;
            border: 1px solid rgba(165, 196, 255, 0.16);
            list-style: none;
            display: flex;
            align-items: center;
            padding-left: 0;
            margin: 5px 0;
            font-family: PingFangSC-Regular;
            justify-content: space-around;

            .status-item {
                text-align: center;

                p {
                    margin: 0;
                }

                .name {
                    font-weight: 400;
                    font-size: 14px;
                    color: #ffffff;
                }

                .value {
                    font-size: 17px;
                    color: #5bfbff;
                    margin: 5px 0 10px 0;
                }
            }
        }

        .item {
            background: url("../assets/images/7.png") no-repeat;
            background-size: 100% 100%;
            display: flex;
            align-items: center;
            padding: 10px;
            margin-bottom: 10px;
            height: 40px;
            font-family: PingFangSC-Regular;

            p {
                margin: 0;
            }

            .name {
                font-weight: 500;
                font-size: 14px;
                color: #bad7ff;
                letter-spacing: 2px;
            }

            .value {
                font-size: 14px;
                color: rgba(255, 255, 255, 0.8);
            }
        }
    }
}

.index {
    font-family: PingFangSC-Regular;
    height: 100%;
    background: url("../assets/index-bg.png") no-repeat;
    background-size: 100% 100%;

    .header {
        background: url("../assets/header-bg.png") no-repeat;
        background-size: 100% 100%;
        height: 65px;
        display: flex;
        position: relative;

        .title {
            margin: 0;
            line-height: 60px;
            font-family: YouSheBiaoTiHei, YouSheBiaoTiHei;
            font-weight: 400;
            font-size: 30px;
            color: #ffffff;
            letter-spacing: 7px;
            text-shadow: 4px 4px 3px rgba(17, 20, 22, 0.25),
                0px 0px 31px rgba(46, 174, 255, 0.41), 0px 0px 1px #ffffff;
            text-align: center;
            font-style: normal;
            text-transform: none;
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
        }
        
        .menu-left {
            margin-left: 20px;
            display: flex;
            height: 100%;
            position: absolute;
            left: 260px;
        }
        
        .menu-right {
            position: absolute !important;
            right: 270px;
            height: 100%;
            display: flex;
        }

        .operate {
            position: absolute;
            height: 55px;
            display: flex;
            right: 10px;
            align-items: center;

            img {
                width: 25px;
                height: 25px;
                cursor: pointer;
            }
        }
    }
}

.operate-btns {
    display: flex;
    justify-content: inline-block;
    align-items: center;

    .operate {
        width: 70px;
        align-items: center;
        background: rgba(51, 122, 255, 0.12);
        border: 1px solid #004093;
        border-radius: 5px;
        height: 30px;
        position: relative;
        left: 20%;
        transform: translateX(-50%);

        .operate-btn {
            width: 80px;
            margin: 0;
            padding: 4px 0;
            cursor: pointer;
            font-size: 14px;
            color: #fff !important;
            border-right: 1px solid rgba(51, 122, 255, 0.12);
        }

        .operate-btn:hover {
            background: rgba(70, 135, 255, 0.8);
        }

    }

    .operate-delete {
        position: relative;
        width: 60px;
        align-items: center;
        justify-content: center;
        margin: 0px 0px 0px 60px !important;
        height: 30px;
        background: rgba(255, 92, 51, 0.19);
        border-radius: 4px 4px 4px 4px;
        border: 1px solid #ff8484;
        color: #ffd7d7;
        cursor: pointer;
        display: flex;
        line-height: 30px;
    }

    .operate-delete:hover {
        background: rgb(220, 93, 93);
    }
}

.clickSubmenu .el-submenu__title:hover+.el-menu {
    display: none !important;
}

::v-deep .el-table {
    color: #ffffff;
    font-weight: 400;
    font-family: PingFangSC-Regular, PingFang SC;
    font-size: 16px;
    width: 100%;
    background-color: transparent !important;

    .el-table__body-wrapper {
        overflow-y: auto;
        overflow-x: auto;
        height: calc(100% - 30px);
        background-color: transparent !important;
    }

    .el-table__header-wrapper {
        th {
            padding: 4px 0 !important;
            height: 35px !important;
            line-height: 35px !important;
        }
    }

    .el-table--medium .el-table__cell {
        padding: 5px 0 !important;

    }




    .el-image {
        width: 65px !important;
        height: 25px !important;

        .el-image__error,
        .el-image__placeholder,
        .el-image__inner {
            width: 65px !important;
            height: 25px !important;
        }
    }
}

::v-deep .el-submenu__title {
    font-size: 20px;
    height: 55px;
    line-height: 55px;

    .gradient-text {
        background: linear-gradient(180deg, #96c3ff 0%, #ffffff 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
    }
}

::v-deep .el-submenu__title:hover {
    background: url("../assets/images/header-bg.png") no-repeat;
    background-size: 100% 90%;
}

::v-deep .el-menu--horizontal>.el-submenu .el-submenu__title:hover {
    background-color: transparent;
}

::v-deep .el-menu--horizontal>.el-submenu.is-active .el-submenu__title {
    border: none;
    background: url("../assets/images/header-bg.png") no-repeat;
    background-size: 100% 110%;
}

.mySubMenu {
    ::v-deep .el-submenu__title:hover {
        background: unset !important;
    }
}

.mySubMenu {
    ::v-deep .el-submenu__title {
        background: unset !important;
    }
}

.left-list {
    list-style: none;
    display: flex;
    padding-left: 0px;
    height: 55px;
    margin: 0;
    line-height: 55px;

    .left-item {
        width: 150px;
        text-align: center;
        margin: 0 10px;

        .gradient-text {
            background: linear-gradient(180deg, #96c3ff 0%, #ffffff 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-size: 22px;
            font-family: YouSheBiaoTiHei, YouSheBiaoTiHei;
        }
    }

    .left-item:hover,
    .is-active {
        cursor: pointer !important;
        background: url("../assets/images/header-bg.png") no-repeat !important;
        background-size: 100% 105% !important;
    }
}

.right-list {
    list-style: none;
    display: flex;
    padding-left: 0px;
    height: 55px;
    margin: 0;
    line-height: 55px;

    .right-item {
        width: 150px;
        text-align: center;
        margin: 0 10px;
        position: relative; /* 添加定位 */
        overflow: hidden; /* 确保背景限制在元素内 */

        .gradient-text {
            background: linear-gradient(180deg, #96c3ff 0%, #ffffff 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-size: 22px;
            font-family: YouSheBiaoTiHei, YouSheBiaoTiHei;
            position: relative; /* 使文本位于伪元素之上 */
            z-index: 2;
        }

        /* 使用伪元素来实现背景图的翻转 */
        &:hover::before,
        &.is-active-right::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url("../assets/images/header-bg.png") no-repeat;
            background-size: 100% 105%;
            transform: scaleX(-1);
            z-index: 1;
        }
    }

    .right-item:hover,
    .is-active-right {
        cursor: pointer !important;
    }
}

.data-info {
    display: flex;
    flex-direction: column;
    padding: 5px 2px;
    color: #ffffff;
}

.task-progress {
    margin-bottom: 5px;
    padding: 0 5px;
}

.progress-item {
    margin-bottom: 4px;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.progress-label {
    line-height: 26px;
    font-size: 15px;
    color: #c3eafc;
    margin: 0;
    flex: 0 0 auto;
}

.progress-value {
    font-size: 14px;
    font-weight: bold;
    color: #ffffff;
    margin: 0;
    flex: 1;
    text-align: right;
}



.progress-bar {
    width: 100%;
    height: 8px;
    background: rgba(0, 0, 0, 0.3);
    border-radius: 4px;
    margin: 4px 0;
    overflow: hidden;
}

.progress-inner {
    height: 100%;
    background: linear-gradient(90deg, #0072ff, #00e1ff);
    border-radius: 4px;
}

.progress-percent {
    font-size: 12px;
    font-weight: bold;
    color: #00e1ff;
    text-align: right;
    margin-top: 2px;
    margin-bottom: 0;
}

.patrol-stats {
    padding: 5px;
    background-color: #021c4c;
    border-radius: 4px;
    border: 1px solid rgba(165, 196, 255, 0.16);
}

.stats-row {
    display: flex;
    justify-content: space-between;
    margin-bottom: 5px;
}

.stats-item {
    display: flex;
    align-items: center;
    width: 30%;
}

.stats-icon {
    width: 30px;
    height: 30px;
    border-radius: 4px;
    display: flex;
    justify-content: center;
    align-items: center;
    margin-right: 5px;
}

.stats-icon.total {
    background-color: rgba(43, 98, 228, 0.2);
    border: 1px solid #2b62e4;
}

.stats-icon.waiting {
    background-color: rgba(18, 115, 195, 0.2);
    border: 1px solid #1273c3;
}

.stats-icon.normal {
    background-color: rgba(0, 163, 54, 0.2);
    border: 1px solid #00a336;
}

.stats-icon.failed {
    background-color: rgba(127, 127, 127, 0.2);
    border: 1px solid #7f7f7f;
}

.stats-icon.exception {
    background-color: rgba(255, 149, 0, 0.2);
    border: 1px solid #ff9500;
}

.stats-icon.warning {
    background-color: rgba(255, 59, 48, 0.2);
    border: 1px solid #ff3b30;
}

.stats-icon img {
    width: 16px;
    height: 16px;
}

.stats-content {
    display: flex;
    flex-direction: column;
}

.stats-label {
    font-size: 12px;
    color: #c3eafc;
    margin-bottom: 1px;
    margin-top: 0;
}

.stats-value {
    font-size: 16px;
    font-weight: bold;
    color: #ffffff;
    margin-top: 0;
    margin-bottom: 0;
}

.center1 {
    background: url("../assets/images/bg.png") no-repeat;
    background-size: 100% 100%;
    height: 64% !important;
    padding: 0.925926vh 0.72916666666667vw 1.2962962962963vh 0.72916666666667vw;

    .center-header {
        background: url("../assets/images/home-head-bg.png") no-repeat;
        background-size: 100% auto;
        height: unset !important;

        .count-list {
            display: flex;
            list-style: none;
            justify-content: space-around;
            padding-left: 0;
            margin: 0;

            // padding-top: 0.64814814814815vh;
            .count-item {
                display: flex;
                align-items: center;
                font-family: PingFangSC-Regular;
                font-weight: 400;
                font-size: 14px;
                color: #daedff;
                text-shadow: 0px 1px 4px rgba(72, 206, 255, 0.66);
            }
        }
        .inner-title {
            font-family: PingFangSC-Regular;
            font-weight: 600;
            font-size: 16px;
            letter-spacing: 2px;
            font-style: normal;
            text-transform: none;
            background: linear-gradient(180deg, #ffffff 0%, #a3d5ff 98%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
    }

    .video-container {
        display: flex;
        height: calc(100% - 20px);

        img {
            width: 50%;
        }
    }
}

.right {
    background: #012462;
    border-radius: 4px 4px 4px 4px;
    padding: 10px;
    height: 100%;

    .operate-wrapper {
        .headtitle {
            background: url("../assets/images/control-bg.png") no-repeat;
            background-size: 100% 100%;
            height: 29px;
            line-height: 20px;

            .title1 {
                font-family: YouSheBiaoTiHei;
                font-weight: 400;
                font-size: 18px;
                margin-top: 25px;
                background: linear-gradient(90deg, #ffffff 0%, #c0e4ff 100%);
                -webkit-background-clip: text;
                -webkit-text-fill-color: transparent;
                text-shadow: 0px 0px 8px rgba(174, 226, 255, 0.8);
            }

            height: unset !important;
            text-align: center;
        }

        .control-btn {
            display: flex;
            justify-content: center;
            margin-top: 15px;

            p {
                width: 80px;
                height: 35px;
                padding: 7px 0px;
                cursor: pointer;
                background: linear-gradient(180deg,
                        rgba(55, 101, 202, 0.3) 0%,
                        #0a2257 32%,
                        #12295d 66%,
                        rgba(49, 103, 226, 0.3) 100%);
                border-radius: 0px 0px 0px 0px;
                border: 1px solid #1b87e3;
                text-align: center;
                font-family: PingFangSC-Regular;
                font-weight: 500;
                font-size: 13px;
                color: #ffffff;
                text-shadow: 0px 0px 15px #084dc9, 0px 0px 5px #1c56c2;
            }

            p:first-child {
                border-radius: 20px 0 0 20px;
            }

            p:last-child {
                border-radius: 0 20px 20px 0;
            }

            p:hover {
                background: #1b87e3;
            }
        }

        .control-btn1 {
            display: flex;
            justify-content: center;

            p {
                width: 105px;
                height: 35px;
                padding: 7px 0px;
                cursor: pointer;
                background: linear-gradient(180deg,
                        rgba(39, 222, 255, 0.29) 0%,
                        #0a2257 32%,
                        #0f275b 48%,
                        #12295d 66%,
                        rgba(52, 212, 255, 0.3) 100%);
                border-radius: 0px 0px 0px 0px;
                border: 1px solid #1b87e3;
                text-align: center;
                font-family: PingFangSC-Regular;
                font-weight: 500;
                font-size: 13px;
                color: #ffffff;
                text-shadow: 0px 0px 15px #084dc9, 0px 0px 5px #1c56c2;
            }

            p:first-child {
                border-radius: 20px 0 0 20px;
            }

            p:last-child {
                border-radius: 0 20px 20px 0;
            }

            p:hover {
                background: #1b87e3;
            }
        }

        .manual-control {
            display: flex;
            justify-content: space-around;
            margin-top: 1vh;

            div {
                width: 49%;
                justify-content: center;
                padding: 8px 0;
                cursor: pointer;
                font-family: PingFangSC-Regular;
                font-weight: 500;
                font-size: 14px;
                color: #4985df;
                text-stroke: 0px #4985df;
                text-shadow: 0px 0px 5px rgba(73, 133, 223, 0.6);

                img {
                    margin-right: 15px;
                    filter: drop-shadow(0px 0px 4px rgba(73, 133, 223, 0.8));
                }
            }

            .pingtai {
                display: flex;
                background: rgba(64, 124, 255, 0.1);
                border-radius: 4px 4px 4px 4px;
                border: 1px solid #4985df;
                align-items: center;

                p {
                    margin: 0;
                }
            }

            .shoudong {
                background: rgba(64, 124, 255, 0.1);
                border-radius: 4px 4px 4px 4px;
                border: 1px solid #4985df;
                display: flex;
                align-items: center;

                p {
                    margin: 0;
                }
            }

            div:hover {
                background: linear-gradient(180deg,
                        rgba(5, 93, 187, 0.75) 0%,
                        rgba(30, 141, 233, 0) 100%);
                border-radius: 4px 4px 4px 4px;
                border: 1px solid #8bc7ff;
                font-family: PingFangSC-Regular;
                font-weight: bold;
                font-size: 14px;
                color: #ffffff;
                text-shadow: 0px 0px 13px #008ee5, 0px 7px 5px rgba(0, 0, 0, 0.55);
            }
        }

                    .tab-control {
            display: flex;
            background: url("../assets/images/tab.png") no-repeat;
            background-size: 100% 100%;
            margin-top: 1vh;

            p {
                width: 50%;
                padding: 8px 0;
                margin: 0;
                text-align: center;
                font-size: 16px;
                cursor: pointer;
                color: rgba(229, 244, 255, 0.8);
                text-shadow: 0px 0px 6px rgba(73, 189, 255, 0.5);
            }

            .activeTab {
                background: url("../assets/images/tab-active.png") no-repeat;
                background-size: 100% 100%;
                // margin: 10px 0;
            }
        }

        .camera {
            border: 1px solid #1994b4;
            border-radius: 21px;
            width: 80%;
            margin: 0 auto;
            margin-bottom: 20px;
            text-align: center;

            p {
                margin: 0;
                padding: 10px 10px;
                cursor: pointer;
                display: inline-block;
            }

            p:hover {
                color: #1994b4;
            }
        }
    }

    .control-panel {
        position: relative;
        margin-top: 20px;
        height: 170px;

        .sector {
            position: absolute;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
            margin-left: -75px;
            z-index: 999;
            box-sizing: content-box;
            width: 150px;
            height: 150px;
            margin: 0 auto;
            border: 2px solid #092556;
            border-radius: 50%;
            background: radial-gradient(circle at center, #0f5499 0%, #03265c 60%, #021947 100%);
            box-shadow: 0 0 15px rgba(0, 112, 230, 0.3);
            overflow: hidden;

            .box {
                transition: 0.5s;
                background: linear-gradient(130deg, #0d5cc3 0%, #5579af 60%, #ffffff 100%);
                position: absolute;
                width: 150px;
                height: 150px;
                border-radius: 0%;
                border: none;
                margin: 0;
                box-shadow: none;
                clip: rect(0, 74px, 74px, 0);
                clip-path: url(#sector);
            }

            .box:hover {
                background: linear-gradient(135deg, #38a2ff 0%, #1277dd 60%, #0e60bd 100%);
                box-shadow: 0 0 10px rgba(52, 152, 255, 0.5);
            }

            .s1 {
                transform: rotate(45deg);
            }

            .s2 {
                transform: rotate(315deg);
            }

            .s3 {
                transform: rotate(225deg);
            }

            .s4 {
                transform: rotate(135deg);
            }

            .df1560-arrow {
                float: none;
                transform: rotate(-45deg);
                width: 100%;
                height: 100%;
                margin: 0;
                padding: 0;
                padding-top: 11px;
                box-sizing: border-box;
                border: none;
                color: white;
                text-align: center;
                
                img {
                    filter: drop-shadow(0px 0px 3px rgba(255, 255, 255, 0.8));
                }
            }

            .center {
                width: 68px;
                height: 68px !important;
                position: absolute;
                left: 39px;
                top: 39px;
                box-sizing: content-box;
                border: 2px solid #092556;
                border-radius: 50%;
                background: radial-gradient(circle at center, #0757c3 0%, #3e5fa1 70%, #172544 100%);
                box-shadow: inset 0 0 8px rgba(0, 34, 77, 0.8);
            }
        }

        .button-bar {
            position: absolute;
            top: 10px;
            left: 50%;
            margin-left: -154px;
            z-index: 555;

            .button-1 {
                line-height: 30px;
                margin: 7px 0;
                border-radius: 9px;
                border: none;
                cursor: pointer;
                color: white;
                // background-color: #0e447b;
                background: linear-gradient(180deg, #468bd9 0%, #003b9e 100%);
                padding-left: 10px;
                padding-right: 10px;
                width: 155px;
                display: inline-block;
                font-size: 14px;
                text-shadow: 0px 0px 4px rgba(28, 168, 255, 0.8);
            }

            .button-1:hover {
                color: #1ccdfb;
            }

            .left1 {
                text-align: left;
            }

            .right1 {
                text-align: right;
            }
        }
    }
}

::v-deep .el-slider__runway {
    height: 6px !important;
}

::v-deep .el-slider__button {
    height: 16px !important;
}

.submenu-list {
    width: 570px;
    list-style: none;
    display: flex;
    z-index: 999;
    margin: 0;
    justify-content: center;
    padding-left: 0;
    position: absolute;
    left: 50%;
    transform: translateX(-50%);

    .submenu-item {
        font-family: PingFangSC-Regular;
        // font-weight: 600;
        font-size: 16px;
        color: #daedff;
        text-align: center;
        line-height: 35px;
        width: 121px;
        flex: 0 0 121px;
        height: 35px;
        background: url("../assets/images/submenu-hover-bg.png") no-repeat;
        background-size: 100% 100%;
    }

    .submenu-item:hover,
    .active {
        cursor: pointer !important;
        background: url("../assets/images/submenu-bg.png") no-repeat !important;
    }
}

.el-menu {
    background: transparent;
    font-family: YouSheBiaoTiHei, YouSheBiaoTiHei;
    font-weight: 400;
    text-align: left;
    font-style: normal;
    text-transform: none;
    height: 55px;

    .el-menu-item {
        font-size: 20px;
        height: 55px;
        line-height: 55px;

        .gradient-text {
            background: linear-gradient(180deg, #96c3ff 0%, #ffffff 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
    }

    .el-menu-item:hover {
        background: url("../assets/images/header-bg.png") no-repeat;
        background-size: 100% 110%;
    }
}

::v-deep .el-menu--horizontal>.el-submenu .el-submenu__title {
    height: 55px;
    line-height: 55px;
}

::v-deep .el-icon-arrow-down:before {
    display: none;
}

.view-toggle {
    display: flex;
    justify-content: right;
    margin: 10px 0;

    .toggle-btn {
        padding: 8px 20px;
        margin: 0 10px;
        background: rgba(64, 124, 255, 0.1);
        border: 1px solid #4985df;
        border-radius: 4px;
        color: #4985df ;
        cursor: pointer;
        transition: all 0.3s ease;
        &:hover {
            background: linear-gradient(180deg, rgba(6, 86, 199, 0.75) 0%, rgba(30, 141, 233, 0) 100%);
            border-color: #8bc7ff;
            color: #ffffff ;
        }

        &.active {
            background: linear-gradient(152deg, rgb(0 122 225 / 90%) 0%, rgb(0 119 255 / 16%) 100%);
            border-color: #8bc7ff;
            color: #ffffff;
        }
    }
}

.map-container {
    height: calc(100% - 70px) !important;
    background: rgba(4, 48, 115, 0.8);
    display: flex;
    justify-content: center;
    align-items: center;

    .map-placeholder {
        position: relative;
        display: inline-block;
        .robot-marker {
            position: absolute;
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 2;  // 设置狗图标的z-index高于路径
        }
    }
}

.task-name {
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    max-width: 175px;
    position: relative;

    .scroll-text {
        display: inline-block;
        white-space: nowrap;
        
        &.animate-scroll {
            animation: scrollText 10s linear infinite;
        }
    }
}

@keyframes scrollText {
    0% {
        transform: translateX(0);
    }

    100% {
        transform: translateX(-100%);
    }
}

/* 添加自定义标签页样式 */
.custom-tabs {
  margin-top: 5px;
  background-color: rgba(5, 24, 66, 0.8);
  border-radius: 4px 4px 0 0;
  padding: 5px 5px 0;
  
  ::v-deep .el-tabs__header {
    margin: 0;
    border-bottom: none;
  }
  
  ::v-deep .el-tabs__nav-wrap::after {
    display: none;
  }
  
  ::v-deep .el-tabs__item {
  
    height: 34px;
    line-height: 34px;
    font-size: 14px;
    color: #a9bbdf;
    border-radius: 4px 4px 0 0;
    transition: all 0.3s;
    background-color: rgba(6, 32, 85, 0.9);
    margin-right: 2px;
    width: 100px;
    text-align: center;
    &.is-active {
      color: #e0fffa;
      font-weight: bold;
      //加点渐变效果
      background: linear-gradient(to bottom, #0059c2, #003775);
      position: relative;
      
      &::after {
        content: '';
        position: absolute;
        bottom: 0;
        left: 0;
        right: 0;
        height: 3px;
        background: linear-gradient(to right, #1227af, #04366b);
        border-radius: 2px;
      }
    }
    
    &:hover {
      color: #ffffff;
    }
  }
  
  ::v-deep .el-tabs__nav {
    border: none;
  }
  
  ::v-deep .el-tabs__active-bar {
    display: none;
  }
}

/* 调整表格与标签页的配合 */
.el-table {
  border-radius: 0 0 4px 4px;
}

/* 强制设置表格体高度一致 */
::v-deep .el-table__body-wrapper {
  min-height: 220px !important;
  max-height: 220px !important;
}

/* 取消按钮白色文字 */
::v-deep .white-text-btn {
  color: #ffffff !important;
}

.progress-label-container {
    margin-bottom: 2px;
    margin-top: 4px;
}

.progress-bar-row {
    display: flex;
    align-items: center;
    margin-bottom: 6px;
}

.progress-bar {
    flex: 1;
    height: 8px;
    background: rgba(0, 0, 0, 0.3);
    border-radius: 4px;
    overflow: hidden;
    margin-right: 10px;
}

.progress-percent {
    font-size: 12px;
    font-weight: bold;
    color: #00e1ff;
    margin: 0;
}

@keyframes float {
    0% {
        transform: translateY(0px);
    }
    50% {
        transform: translateY(-10px);
    }
    100% {
        transform: translateY(0px);
    }
}

.dog-animation-wrapper {
    position: absolute;
    top: 20%;
    width: 100px;
    height: 100px;
    animation-name: dogFloat;
    animation-duration: 2s;
    animation-iteration-count: infinite;
    animation-timing-function: ease-in-out;
}

@keyframes dogFloat {
    from { top: 20%; }
    50% { top: 15%; }
    to { top: 20%; }
}
</style>
<style lang="scss" scoped>
.real-play {
    ::v-deep {
        ul.video-operate-ul {
            list-style: none;
            padding: 0;
        }

        ul {
            margin: 0;
            list-style: none;
        }
    }
}

#realPlayContainer.real-play ::v-deep .multiple-win-wrap {
    height: 100%;
    padding-right: 0;

    .multiple-video-show ul#video-content li div.win-content {
        background-color: #0e1e3f;
        height: 460px;

        .play-state-icon {
            color: #161523;
        }
    }

    .multiple-video-show ul#video-content li.checked>div {
        border-color: transparent;
    }

    #video-content {
        margin: 0;
        padding: 0;
    }
}

#realPlayContainer1.real-play ::v-deep .multiple-win-wrap {
    height: 100%;
    padding-right: 0;

    .multiple-video-show ul#video-content li div.win-content {
        background-color: #0e1e3f;
        height: 460px;

        .play-state-icon {
            color: #161523;
        }
    }

    .multiple-video-show ul#video-content li.checked>div {
        border-color: transparent;
    }

    #video-content {
        margin: 0;
        padding: 0;
    }
}

.hover-effect {
    transition: all 0.3s ease;

    &:hover {
        background-color: #723dc7 !important;
        box-shadow: 0 4px 12px rgba(2, 0, 0, 0.2);
        transform: scale(1.10);
    }
}

.plan-add {
    width: 100%;
    height: 100%;
    margin-left: 10px;
    padding: 20px;

    display: flex;
    flex-direction: column;

    .left-content {
        background: rgba(9, 40, 94, 0.7);
        height: 100%;
        width: 100%;

        .header {
            margin: 0 15px;
            border-bottom: 1px solid rgba(26, 80, 175, 0.59);
            padding-bottom: 5px;
            position: relative;
            height: 10px;

            span {
                font-size: 20px;
                font-family: YouSheBiaoTiHei;
                color: #aee2ff;
                margin-left: 5px;
            }
        }

        .task {
            ::v-deep .el-form-item__content {
                width: 80%;
            }
        }
    }

    .right-content {
        background: rgba(9, 40, 94, 0.7);
        padding: 0 15px;
        height: 100%;

        .header {
            // display: flex;
            // margin: 0 15px;
            border-bottom: 1px solid rgba(26, 80, 175, 0.59);
            padding-bottom: 5px;
            position: relative;

            span {
                font-size: 20px;
                font-family: YouSheBiaoTiHei;
                color: #aee2ff;
                margin-left: 5px;
            }
        }
    }
}

.el-tree {
    margin: 20px 0px 0px 10px;
}

::v-deep .el-form-item--medium .el-form-item__label {
    line-height: 36px;
    color: #ffffff;
}

::v-deep .el-dialog {
    height: 775px !important;
}

.micro-card {
    background: rgba(9, 40, 94, 0.7);
    border: none;
    margin-bottom: 20px;

    .listForm {
        margin-bottom: 20px;
    }

    ::v-deep .el-form-item__label {
        color: #ffffff;
    }

    ::v-deep .el-input__inner {
        background: rgba(255, 255, 255, 0.1);
        border: 1px solid rgba(255, 255, 255, 0.2);
        color: #ffffff;
    }

    ::v-deep .el-select .el-input__inner {
        background: rgba(255, 255, 255, 0.1);
        border: 1px solid rgba(255, 255, 255, 0.2);
        color: #ffffff;
    }

    ::v-deep .el-table {
        background: transparent;
        color: #ffffff;

        th {
            background: rgba(255, 255, 255, 0.1);
            color: #ffffff;
        }

        td {
            background: transparent;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
    }

    .operate-btns {
        display: flex;
        justify-content: center;
        align-items: center;

        .operate {
            display: flex;
            gap: 10px;

            .operate-btn {
                cursor: pointer;
                color: #409EFF;
                margin: 0 5px;

                &:hover {
                    color: #66b1ff;
                }
            }
        }
    }
}
</style>

<style scoped>
.map-container {
    width: 100%;
    height: 100%;
    overflow: hidden;
    position: relative;
    user-select: none;
}

.map-placeholder {
    width: 100%;
    height: 100%;
    overflow: hidden;
    position: relative;
    cursor: grab;
    user-select: none;
    -webkit-user-drag: none;
}

.map-placeholder:active {
    cursor: grabbing;
}

.map-content {
    position: relative;
    transition: transform 0.1s ease-out;
    user-select: none;
    -webkit-user-drag: none;
}

.robot-marker {
    position: absolute;
    transform: translate(-50%, -50%);
    pointer-events: none;
    user-select: none;
    -webkit-user-drag: none;
}

.robot-marker img {
    user-select: none;
    -webkit-user-drag: none;
}

.map-update-btn {
    width: 120px !important;
    position: absolute;
    bottom: 10px;
    right: 10px;
    z-index: 1000;
}

@keyframes float {
    0% {
        transform: translateY(0px);
    }
    50% {
        transform: translateY(-10px);
    }
    100% {
        transform: translateY(0px);
    }
}
</style>