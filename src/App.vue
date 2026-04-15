<template>
  <div class="app-container">
    <!-- 1. 顶部导航栏 -->
    <header class="header">
      <div class="header-left">
        <el-icon class="header-icon"><Platform /></el-icon>
        <h1>柔性作业车间调度模拟系统 <span class="version-tag">PRO v2.1</span></h1>
      </div>
      <div class="header-actions">
        <el-button 
          type="primary" 
          @click="startSchedule" 
          :loading="isLoading"
          class="center-btn"
          style="width: 130px !important;"
        >
          <el-icon class="el-icon--left"><VideoPlay /></el-icon>
          {{ isLoading ? '算法运行中...' : '启动调度引擎' }}
        </el-button>
        <el-button plain @click="resetPage" class="center-btn" style="width: 100px !important;">
          <el-icon class="el-icon--left"><RefreshLeft /></el-icon>重置
        </el-button>
      </div>
    </header>

    <!-- 2. 主体布局 -->
    <div class="main-body">
      <!-- 左侧控制面板 -->
      <aside class="sidebar">
        <!-- 算例参数配置 -->
        <div class="sidebar-card">
          <div class="card-header">
            <el-icon><Setting /></el-icon><h3>调度环境配置</h3>
          </div>
          <el-form :model="formData" label-position="top" class="param-form">
            <el-form-item label="算例模式">
              <el-radio-group v-model="formData.mode" size="small" class="full-width-radio">
                <el-radio-button label="benchmark">标准测试集</el-radio-button>
                <el-radio-button label="random">随机生成</el-radio-button>
              </el-radio-group>
            </el-form-item>

            <template v-if="formData.mode === 'benchmark'">
              <el-form-item label="选择算例">
                <el-select v-model="formData.datasetId" placeholder="请选择" size="small" style="width: 100%">
                  <el-option label="Mk01 (10×6)" value="mk01" />
                  <el-option label="Mk02 (10×6)" value="mk02" />
                  <el-option label="Kacem-01 (8×8)" value="kacem01" />
                </el-select>
              </el-form-item>
            </template>
            <template v-else>
              <el-row :gutter="10">
                <el-col :span="12">
                  <el-form-item label="作业数"><el-input-number v-model="formData.jobNum" :min="1" size="small" style="width: 100%"/></el-form-item>
                </el-col>
                <el-col :span="12">
                  <el-form-item label="机器数"><el-input-number v-model="formData.machineNum" :min="1" size="small" style="width: 100%"/></el-form-item>
                </el-col>
              </el-row>
            </template>

            <el-divider border-style="dashed" style="margin: 10px 0;"></el-divider>

            <el-form-item label="算法迭代次数">
              <el-input-number v-model="formData.iterationNum" :min="10" :max="5000" :step="100" size="small" style="width: 100%"/>
            </el-form-item>
            
            <el-form-item label="多目标偏好 (时间 vs 能耗)">
              <el-slider v-model="formData.weight" :min="0" :max="100" size="small" :format-tooltip="val => val + '%'"/>
              <div class="weight-desc">
                <span>时间优先</span>
                <span>均衡</span>
                <span>能耗优先</span>
              </div>
            </el-form-item>
          </el-form>
        </div>

        <!-- 数据导出面板 -->
        <div class="sidebar-card">
          <div class="card-header">
            <el-icon><Download /></el-icon><h3>数据导出</h3>
          </div>
          <div class="action-buttons">
            <el-button type="success" plain @click="exportChart" size="small" :disabled="!isDataGenerated">
              <el-icon class="el-icon--left"><Picture /></el-icon>保存高清图表 (PNG)
            </el-button>
            <el-button type="primary" plain @click="exportData" size="small" :disabled="!isDataGenerated">
              <el-icon class="el-icon--left"><Document /></el-icon>导出调度方案 (JSON)
            </el-button>
          </div>
        </div>
      </aside>

      <!-- 右侧内容区 -->
      <div class="content-wrapper">
        <!-- 3. 核心指标看板 (Dashboard) -->
        <div class="kpi-dashboard" v-if="isDataGenerated">
          <div class="kpi-card">
            <div class="kpi-icon blue"><el-icon><Timer /></el-icon></div>
            <div class="kpi-info">
              <span class="label">最大完工时间 (Makespan)</span>
              <span class="value">{{ summaryData.makespan }} <small>h</small></span>
            </div>
          </div>
          <div class="kpi-card">
            <div class="kpi-icon green"><el-icon><Lightning /></el-icon></div>
            <div class="kpi-info">
              <span class="label">综合能耗 (Energy)</span>
              <span class="value">{{ summaryData.energy }} <small>kWh</small></span>
            </div>
          </div>
          <div class="kpi-card">
            <div class="kpi-icon orange"><el-icon><DataAnalysis /></el-icon></div>
            <div class="kpi-info">
              <span class="label">设备平均利用率</span>
              <span class="value">{{ summaryData.utilization }} <small>%</small></span>
            </div>
          </div>
          <div class="kpi-card">
            <div class="kpi-icon purple"><el-icon><Cpu /></el-icon></div>
            <div class="kpi-info">
              <span class="label">算法求解耗时</span>
              <span class="value">{{ summaryData.runtime }} <small>s</small></span>
            </div>
          </div>
        </div>

        <!-- 4. 风险评估面板 -->
        <div class="risk-panel" v-if="isDataGenerated">
          <div class="risk-header">
            <el-icon><Warning /></el-icon>
            <span>风险评估 (Risk Assessment)</span>
            <el-tag :type="overallRiskLevel.type" size="small" effect="dark">
              {{ overallRiskLevel.label }}
            </el-tag>
          </div>
          <div class="risk-content">
            <div v-for="(risk, index) in machineRisks" :key="index" class="risk-item">
              <div class="risk-label">
                <span>机器 M-{{ risk.machineId }}</span>
                <span class="risk-value" :class="risk.level">{{ risk.percentage }}%</span>
              </div>
              <el-progress
                :percentage="risk.percentage"
                :color="getRiskColor(risk.percentage)"
                :stroke-width="12"
                :show-text="false"
              />
              <div class="risk-detail">
                <span>冲突任务: {{ risk.conflictCount }} 个</span>
                <span>时间重叠: {{ risk.overlapTime }}h</span>
              </div>
            </div>
          </div>
        </div>

        <!-- 5. 图表/数据 表格区域 -->
        <main class="main-visual">
          <el-tabs v-model="activeTab" class="custom-tabs">
            <el-tab-pane label="模糊调度甘特图" name="gantt">
              <div ref="ganttChartRef" class="chart-box">
                <div v-if="!isDataGenerated" class="chart-empty">
                  <el-icon class="empty-icon"><Odometer /></el-icon>
                  <p>系统就绪，等待调度引擎分配任务...</p>
                </div>
              </div>
            </el-tab-pane>
            <el-tab-pane label="算法收敛曲线" name="curve">
              <div ref="curveChartRef" class="chart-box"></div>
            </el-tab-pane>
            <el-tab-pane label="3D帕累托前沿" name="pareto">
              <div ref="paretoChartRef" class="chart-box">
                <div v-if="!isDataGenerated" class="chart-empty">
                  <el-icon class="empty-icon"><Odometer /></el-icon>
                  <p>系统就绪，等待调度引擎生成帕累托前沿...</p>
                </div>
              </div>
            </el-tab-pane>
            <el-tab-pane label="调度明细表 (Data Grid)" name="table">
              <div class="table-box">
                <el-table :data="tableData" height="100%" stripe style="width: 100%" border size="small">
                  <el-table-column prop="job_id" label="工件编号" width="90" align="center">
                    <template #default="scope"><el-tag size="small">Job-{{scope.row.job_id}}</el-tag></template>
                  </el-table-column>
                  <el-table-column prop="machine_id" label="分配机器" width="100" align="center">
                    <template #default="scope">M-{{scope.row.machine_id}}</template>
                  </el-table-column>
                  <el-table-column label="最乐观时间 (Optimistic)" align="center">
                    <el-table-column label="开始" width="90" align="right">
                      <template #default="scope"><span class="time-text">{{scope.row.start_time[0].toFixed(1)}}</span></template>
                    </el-table-column>
                    <el-table-column label="结束" width="90" align="right">
                      <template #default="scope"><span class="time-text">{{scope.row.completion_time[0].toFixed(1)}}</span></template>
                    </el-table-column>
                  </el-table-column>
                  <el-table-column label="最可能时间 (Most Likely)" align="center">
                    <el-table-column label="开始" width="90" align="right">
                      <template #default="scope"><span class="time-text core">{{scope.row.start_time[1].toFixed(1)}}</span></template>
                    </el-table-column>
                    <el-table-column label="结束" width="90" align="right">
                      <template #default="scope"><span class="time-text core">{{scope.row.completion_time[1].toFixed(1)}}</span></template>
                    </el-table-column>
                  </el-table-column>
                  <el-table-column label="最悲观时间 (Pessimistic)" align="center">
                    <el-table-column label="结束" width="100" align="right">
                      <template #default="scope"><span class="time-text">{{scope.row.completion_time[2].toFixed(1)}}</span></template>
                    </el-table-column>
                  </el-table-column>
                </el-table>
              </div>
            </el-tab-pane>
          </el-tabs>
        </main>

      </div>
    </div>

    <!-- 6. 底部状态栏 -->
    <footer class="footer-bar">
      <div class="footer-left">
        <el-icon color="#67C23A"><CircleCheckFilled /></el-icon> Engine API Connected
      </div>
      <div class="footer-right">
        <span>Current Model: FBEA-Core v3.0</span>
        <el-divider direction="vertical" />
        <span>RAM Usage: {{ (Math.random() * 20 + 30).toFixed(1) }} MB</span>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, nextTick, computed, watch, reactive } from 'vue';
import * as echarts from 'echarts';
import 'echarts-gl';
import { ElMessage } from 'element-plus';

// 图标引入
import {
  Platform, VideoPlay, RefreshLeft, Setting, Download,
  Picture, Document, Timer, Lightning, DataAnalysis,
  Cpu, Odometer, CircleCheckFilled, Warning
} from '@element-plus/icons-vue';

// --- 状态定义 ---
const formData = reactive({
  mode: 'benchmark',
  datasetId: 'mk01',
  jobNum: 10,
  machineNum: 6,
  iterationNum: 200,
  weight: 50
});

const activeTab = ref('gantt'); // 默认换成甘特图
const curveChartRef = ref(null);
const ganttChartRef = ref(null);
const paretoChartRef = ref(null);
let curveChart = null;
let ganttChart = null;
let paretoChart = null;

const curveData = ref([]); 
const ganttData = ref([]); 
const tableData = ref([]);
const rawBackendData = ref(null); 
const isLoading = ref(false);

const isDataGenerated = computed(() => ganttData.value.length > 0);

// KPI 数据
const summaryData = reactive({
  makespan: 0,
  energy: 0,
  utilization: 0,
  runtime: 0
});

// 风险评估数据
const machineRisks = ref([]);

// 整体风险等级
const overallRiskLevel = computed(() => {
  if (machineRisks.value.length === 0) {
    return { label: '无数据', type: 'info' };
  }
  // 取最大风险值作为整体风险（木桶效应）
  const maxRisk = Math.max(...machineRisks.value.map(r => r.percentage));
  if (maxRisk < 30) return { label: '低风险', type: 'success' };
  if (maxRisk < 60) return { label: '中等风险', type: 'warning' };
  return { label: '高风险', type: 'danger' };
});

// 获取风险颜色
const getRiskColor = (percentage) => {
  if (percentage < 30) return '#67C23A';  // 绿色 - 低风险
  if (percentage < 60) return '#E6A23C';  // 橙色 - 中风险
  return '#F56C6C';  // 红色 - 高风险
};

// 计算风险评估
const calculateRiskAssessment = (operations) => {
  if (!operations || operations.length === 0) return;

  const machineGroups = {};

  // 按机器分组
  operations.forEach(op => {
    if (!machineGroups[op.machine_id]) {
      machineGroups[op.machine_id] = [];
    }
    machineGroups[op.machine_id].push(op);
  });

  const risks = [];

  // 计算每台机器的风险
  for (const [machineId, ops] of Object.entries(machineGroups)) {
    // 按开始时间排序
    ops.sort((a, b) => a.start_time[0] - b.start_time[0]);

    let conflictCount = 0;
    let totalOverlapTime = 0;

    // 检测任务重叠（使用最乐观开始时间和最悲观结束时间）
    for (let i = 0; i < ops.length; i++) {
      for (let j = i + 1; j < ops.length; j++) {
        const op1 = ops[i];
        const op2 = ops[j];

        // 如果 op2 的最乐观开始时间 < op1 的最悲观结束时间，存在潜在冲突
        if (op2.start_time[0] < op1.completion_time[2]) {
          conflictCount++;
          // 计算重叠时间
          const overlapStart = op2.start_time[0];
          const overlapEnd = Math.min(op1.completion_time[2], op2.completion_time[2]);
          totalOverlapTime += Math.max(0, overlapEnd - overlapStart);
        }
      }
    }

    // 计算风险百分比（基于重叠时间占比）
    const makespan = Math.max(...ops.map(op => op.completion_time[2]));
    // 总任务执行时间（所有任务最悲观结束时间 - 最乐观开始时间之和）
    const totalTaskTime = ops.reduce((sum, op) => sum + (op.completion_time[2] - op.start_time[0]), 0);
    // 风险 = 重叠时间 / 总任务时间 × 100，再乘以一个系数放大
    // 这样轻度重叠（如10%）显示为中低风险，严重重叠（如50%+）显示为高风险
    const overlapRatio = totalTaskTime > 0 ? (totalOverlapTime / totalTaskTime) * 100 : 0;
    const riskPercentage = Math.min(100, Math.round(overlapRatio * 2.5)); // 放大2.5倍，让30%重叠达到75%风险

    // 确定风险等级
    let level = 'low';
    if (riskPercentage >= 60) level = 'high';
    else if (riskPercentage >= 30) level = 'medium';

    risks.push({
      machineId: parseInt(machineId),
      percentage: riskPercentage,
      level,
      conflictCount,
      overlapTime: totalOverlapTime.toFixed(1)
    });
  }

  // 按机器ID排序
  risks.sort((a, b) => a.machineId - b.machineId);
  machineRisks.value = risks;
};

// 帕累托前沿数据
const paretoData = ref([]);

// 生成帕累托前沿模拟数据（三目标：makespan, energy, 模糊度）
const generateParetoData = (baseMakespan, baseEnergy) => {
  const data = [];
  const numPoints = 50;

  for (let i = 0; i < numPoints; i++) {
    // 生成帕累托前沿上的点（非支配解）
    const t = i / (numPoints - 1);

    // makespan 和 energy 通常是此消彼长的关系
    const makespan = baseMakespan * (0.8 + 0.4 * t);
    const energy = baseEnergy * (1.2 - 0.4 * t);

    // 模糊度（时间不确定性）作为第三个维度
    const fuzziness = 5 + 15 * Math.sin(t * Math.PI) + Math.random() * 3;

    // 根据距离理想点的距离分配颜色（越近越好）
    const idealMakespan = baseMakespan * 0.8;
    const idealEnergy = baseEnergy * 0.8;
    const distance = Math.sqrt(
      Math.pow((makespan - idealMakespan) / baseMakespan, 2) +
      Math.pow((energy - idealEnergy) / baseEnergy, 2)
    );

    data.push({
      value: [makespan, energy, fuzziness],
      itemStyle: {
        color: distance < 0.15 ? '#67C23A' : distance < 0.3 ? '#E6A23C' : '#F56C6C',
        opacity: 0.8
      }
    });
  }

  // 添加理想点（参考点）
  data.push({
    value: [baseMakespan * 0.8, baseEnergy * 0.8, 5],
    itemStyle: {
      color: '#409EFF',
      symbolSize: 15,
      opacity: 1
    },
    symbol: 'diamond',
    symbolSize: 15
  });

  return data;
};

// --- 核心业务逻辑 ---
const startSchedule = async () => {
  if (isLoading.value) return;
  isLoading.value = true;
  curveData.value = [];
  ganttData.value =[];
  tableData.value =[];

  // 模拟算法运行过程
  let step = 0;
  const totalSteps = 10;
  const timer = setInterval(() => {
    step++;
    if (step === totalSteps) {
      clearInterval(timer);
      finishScheduling();
    }
  }, 300);
};

const finishScheduling = async () => {
  try {
    const result = await getMockJson(); 
    if (result?.solutions?.length > 0) {
      const bestSolution = result.solutions[0]; 
      rawBackendData.value = result;
      
      // 更新KPI面板
      summaryData.makespan = bestSolution.makespan_c1;
      summaryData.energy = bestSolution.energy_c2;
      summaryData.utilization = bestSolution.utilization;
      summaryData.runtime = result.runtime_seconds;

      // 更新表格和图表数据
      tableData.value = bestSolution.gantt_operations.sort((a,b) => a.start_time[0] - b.start_time[0]);
      ganttData.value = adaptGanttDataFromBackend(bestSolution.gantt_operations);
      curveData.value = mockConvergenceFromResult(bestSolution.makespan_c1, formData.iterationNum);

      // 计算风险评估
      calculateRiskAssessment(bestSolution.gantt_operations);

      // 生成帕累托前沿数据
      paretoData.value = generateParetoData(bestSolution.makespan_c1, bestSolution.energy_c2);

      renderCharts();
      ElMessage.success('计算完毕，已生成最优调度方案');
    }
  } catch (error) {
    ElMessage.error('请求失败');
  } finally {
    isLoading.value = false;
  }
};

const adaptGanttDataFromBackend = (operations) => {
  if (!operations) return[];

  // 1. 按机器进行分组
  const machineOps = {};
  operations.forEach(op => {
    if (!machineOps[op.machine_id]) machineOps[op.machine_id] =[];
    machineOps[op.machine_id].push(op);
  });

  const processedOps =[];

  // 2. 对每台机器内部的任务进行重叠检测与轨道分配
  for (const mId in machineOps) {
    // 按最乐观开始时间进行排序
    const ops = machineOps[mId].sort((a, b) => a.start_time[0] - b.start_time[0]);
    
    // tracks 数组用来记录每一条轨道当前被占用到的最晚时间 (最悲观结束时间)
    const tracks =[]; 

    ops.forEach(op => {
      let assignedTrack = -1;
      // 遍历现有的轨道，看哪条轨道是空闲的
      for (let i = 0; i < tracks.length; i++) {
        // 如果该轨道之前的任务的最悲观结束时间 <= 当前任务的最乐观开始时间，说明不重叠
        if (tracks[i] <= op.start_time[0]) {
          assignedTrack = i;
          tracks[i] = op.completion_time[2]; // 更新该轨道的占用时间
          break;
        }
      }
      
      // 如果现有轨道都冲突，就开辟一条新轨道
      if (assignedTrack === -1) {
        assignedTrack = tracks.length;
        tracks.push(op.completion_time[2]);
      }
      
      // 将计算出的轨道号存入数据
      op.track_index = assignedTrack;
    });

    // 记录这台机器一共分了几个轨道，方便后面计算高度
    const maxTracks = tracks.length;
    
    ops.forEach(op => {
      processedOps.push({
        ...op,
        max_tracks: maxTracks 
      });
    });
  }

  // 3. 映射成 ECharts 需要的 value 格式
  return processedOps.map(op => {
    return {
      name: `机器 ${op.machine_id}`,
      value:[
        op.machine_id - 1,      // 0: Y轴机器索引
        op.start_time[0],       // 1: 最乐观开始
        op.start_time[1],       // 2: 最可能开始
        op.completion_time[1],  // 3: 最可能结束
        op.completion_time[2],  // 4: 最悲观结束
        op.job_id,              // 5: 工件编号
        op.track_index,         // 6: 分配的轨道索引 (例如 0, 1)
        op.max_tracks           // 7: 该机器总轨道数
      ],
      meta: { ...op },
      itemStyle: { color: getJobColor(op.job_id) }
    };
  });
};

const mockConvergenceFromResult = (finalVal, iterations) => {
  const data =[];
  let current = finalVal * 1.8;
  for (let i = 0; i <= iterations; i+= Math.max(1, Math.floor(iterations/50))) {
    if (i > 0) current = current - (current - finalVal) * (Math.random() * 0.15 + 0.05);
    data.push([i, Math.max(finalVal, current)]);
  }
  return data;
};

const getJobColor = (id) => {
  // 更具现代感的色系
  const colors =['#3AA1FF', '#36CBCB', '#4ECB73', '#FBD437', '#F2637B', '#975FE5', '#F22613', '#E67E22', '#8E44AD', '#2C3E50'];
  return colors[(id - 1) % colors.length] || '#3AA1FF';
};

// --- 图表渲染 ---
const renderCharts = () => {
  nextTick(() => {
    if (activeTab.value === 'curve') {
      if (ganttChart) { ganttChart.dispose(); ganttChart = null; }
      if (paretoChart) { paretoChart.dispose(); paretoChart = null; }
      initCurveChart();
    } else if (activeTab.value === 'gantt') {
      if (curveChart) { curveChart.dispose(); curveChart = null; }
      if (paretoChart) { paretoChart.dispose(); paretoChart = null; }
      initGanttChart();
    } else if (activeTab.value === 'pareto') {
      if (curveChart) { curveChart.dispose(); curveChart = null; }
      if (ganttChart) { ganttChart.dispose(); ganttChart = null; }
      initParetoChart();
    }
  });
};

const initCurveChart = () => {
  if (!curveChartRef.value || curveData.value.length === 0) return;
  if (curveChart) curveChart.dispose();
  
  curveChart = echarts.init(curveChartRef.value);
  curveChart.setOption({
    tooltip: { trigger: 'axis', backgroundColor: 'rgba(255,255,255,0.9)', padding: 10, borderRadius: 8 },
    xAxis: { type: 'value', name: 'Iterations', boundaryGap: false, splitLine: { show: true, lineStyle: { type: 'dashed', color: '#eee' }} },
    yAxis: { type: 'value', name: 'Fitness (Makespan)', scale: true, splitLine: { lineStyle: { type: 'dashed', color: '#eee' }} },
    series:[{
      data: curveData.value, 
      type: 'line', 
      smooth: true,
      symbol: 'none',
      lineStyle: { width: 3, color: '#3AA1FF' },
      areaStyle: {
        color: new echarts.graphic.LinearGradient(0, 0, 0, 1,[
          { offset: 0, color: 'rgba(58,161,255,0.5)' },
          { offset: 1, color: 'rgba(58,161,255,0.05)' }
        ])
      }
    }],
    grid: { left: 50, right: 40, top: 30, bottom: 40 }
  });
};

const initGanttChart = () => {
  if (!ganttChartRef.value || ganttData.value.length === 0) return;
  if (ganttChart) ganttChart.dispose();
  
  ganttChart = echarts.init(ganttChartRef.value);
  const maxMachineId = Math.max(...ganttData.value.map(d => d.meta.machine_id));
  const machines = Array.from({ length: maxMachineId }, (_, i) => `M-${i + 1}`);

  ganttChart.setOption({
    tooltip: {
      backgroundColor: 'rgba(25, 28, 34, 0.9)', // 暗色Tooltip显得更专业
      textStyle: { color: '#fff' },
      borderWidth: 0,
      formatter: (params) => {
        const m = params.data.meta;
        return `
          <div style="font-size:13px; line-height: 1.8; min-width: 150px;">
            <div style="border-bottom:1px solid #444; padding-bottom:5px; margin-bottom:5px; font-weight:bold; color:${params.color}">
              <span style="display:inline-block; width:8px; height:8px; border-radius:50%; background:${params.color}; margin-right:5px;"></span>
              Job ${m.job_id} <span style="color:#aaa; font-size:12px; margin-left:5px;">(M-${m.machine_id})</span>
            </div>
            <div style="display:flex; justify-content:space-between;">
              <span style="color:#888;">Optimistic:</span> <span>${m.start_time[0].toFixed(1)} ~ ${m.completion_time[0].toFixed(1)}</span>
            </div>
            <div style="display:flex; justify-content:space-between; font-weight:bold;">
              <span style="color:#409eff;">Most Likely:</span> <span>${m.start_time[1].toFixed(1)} ~ ${m.completion_time[1].toFixed(1)}</span>
            </div>
            <div style="display:flex; justify-content:space-between;">
              <span style="color:#888;">Pessimistic:</span> <span>${m.start_time[2].toFixed(1)} ~ ${m.completion_time[2].toFixed(1)}</span>
            </div>
          </div>
        `;
      }
    },
    xAxis: { 
      type: 'value', 
      position: 'top', 
      splitLine: { lineStyle: { type: 'dashed', color: '#eee' } },
      axisLabel: { formatter: '{value} h' }
    },
    yAxis: { 
      type: 'category', 
      data: machines, 
      inverse: true,
      axisTick: { show: false },
      axisLine: { lineStyle: { color: '#e0e0e0' } },
      axisLabel: { fontWeight: 'bold', color: '#666' }
    }, 
    series:[{
      type: 'custom',
      renderItem: renderGanttItem,
      encode: { x:[1, 2, 3, 4], y: 0 }, 
      data: ganttData.value
    }],
    grid: { left: 60, right: 30, top: 40, bottom: 20 },
    dataZoom:[{ type: 'inside' }] 
  });
};

const renderGanttItem = (params, api) => {
  const categoryIndex = api.value(0);
  const optStart = api.coord([api.value(1), categoryIndex]); 
  const coreStart = api.coord([api.value(2), categoryIndex]); 
  const coreEnd = api.coord([api.value(3), categoryIndex]);   
  const pesEnd = api.coord([api.value(4), categoryIndex]);    
  
  // 获取刚刚计算好的轨道数据
  const jobId = api.value(5);
  const trackIndex = api.value(6);
  const maxTracks = api.value(7);
  
  // 获取这台机器(这一个Y轴类目)的总高度
  const rowHeight = api.size([0, 1])[1];
  
  // 设置上下内边距，防止挨得太紧
  const padding = 6; 
  const availableHeight = rowHeight - padding * 2;
  
  // 计算每一条轨道分到的高度
  const trackHeight = availableHeight / maxTracks;

  // 根据轨道高度，定义图形的粗细
  const coreHeight = trackHeight * 0.75;  // 核心时间实心块高度
  const fuzzyHeight = trackHeight * 0.2;  // 模糊时间虚线框高度

  // 计算这台机器区域的最顶端 Y 坐标
  const rowTopY = optStart[1] - rowHeight / 2;
  
  // 计算当前任务所在的轨道的中心 Y 坐标
  const trackCenterY = rowTopY + padding + (trackIndex * trackHeight) + (trackHeight / 2);

  // 得出最终绘制图形的起始 Y 坐标
  const coreYPos = trackCenterY - coreHeight / 2;     
  const fuzzyYPos = trackCenterY - fuzzyHeight / 2;     

  // 1. 模糊区间 (最乐观 -> 最悲观)
  const fuzzyRect = echarts.graphic.clipRectByRect({
    x: optStart[0], y: fuzzyYPos, width: pesEnd[0] - optStart[0], height: fuzzyHeight
  }, { x: params.coordSys.x, y: params.coordSys.y, width: params.coordSys.width, height: params.coordSys.height });

  // 2. 核心区间 (最可能开始 -> 最可能结束)
  const coreRect = echarts.graphic.clipRectByRect({
    x: coreStart[0], y: coreYPos, width: coreEnd[0] - coreStart[0], height: coreHeight
  }, { x: params.coordSys.x, y: params.coordSys.y, width: params.coordSys.width, height: params.coordSys.height });

  const baseColor = api.style().fill; 
  const children =[];

  // 渲染模糊层 (半透明细虚线)
  if (fuzzyRect) {
    children.push({
      type: 'rect',
      shape: fuzzyRect,
      style: { fill: baseColor, opacity: 0.3, stroke: baseColor, lineWidth: 1, lineDash: [2, 2], borderRadius: 2 }
    });
  }

  // 渲染核心层 (带阴影的实心块)
  if (coreRect) {
    children.push({
      type: 'rect',
      shape: coreRect,
      style: { fill: baseColor, shadowBlur: 2, shadowColor: 'rgba(0,0,0,0.15)', shadowOffsetY: 1, borderRadius: 3 }
    });
  }

  // 渲染居中文字
  if (coreRect && coreRect.width > 16) {
    children.push({
      type: 'text',
      style: {
        text: `J${jobId}`, 
        x: coreStart[0] + (coreEnd[0] - coreStart[0]) / 2,
        y: trackCenterY, 
        fill: '#fff',
        font: 'bold 10px sans-serif', // 字体略微调小以适应多行
        textAlign: 'center',
        textVerticalAlign: 'middle'
      }
    });
  }

  return { type: 'group', children: children };
};

const initParetoChart = () => {
  if (!paretoChartRef.value || paretoData.value.length === 0) return;
  if (paretoChart) paretoChart.dispose();

  paretoChart = echarts.init(paretoChartRef.value);

  paretoChart.setOption({
    tooltip: {
      formatter: (params) => {
        const [makespan, energy, fuzziness] = params.value;
        return `
          <div style="font-size:13px; line-height: 1.8;">
            <div style="font-weight:bold; margin-bottom:5px;">帕累托解</div>
            <div>完工时间: <b>${makespan.toFixed(2)}</b> h</div>
            <div>能耗: <b>${energy.toFixed(2)}</b> kWh</div>
            <div>模糊度: <b>${fuzziness.toFixed(2)}</b></div>
          </div>
        `;
      }
    },
    visualMap: {
      show: false,
      dimension: 2,
      min: 0,
      max: 25,
      inRange: {
        color: ['#67C23A', '#E6A23C', '#F56C6C']
      }
    },
    xAxis3D: {
      name: '最大完工时间 (h)',
      type: 'value',
      nameTextStyle: { fontSize: 12 }
    },
    yAxis3D: {
      name: '能耗 (kWh)',
      type: 'value',
      nameTextStyle: { fontSize: 12 }
    },
    zAxis3D: {
      name: '模糊度',
      type: 'value',
      nameTextStyle: { fontSize: 12 }
    },
    grid3D: {
      boxWidth: 200,
      boxHeight: 150,
      boxDepth: 100,
      viewControl: {
        projection: 'perspective',
        autoRotate: true,
        autoRotateSpeed: 5,
        beta: 40,
        alpha: 30,
        distance: 300
      },
      light: {
        main: {
          intensity: 1.2,
          shadow: true
        },
        ambient: {
          intensity: 0.3
        }
      }
    },
    series: [{
      type: 'scatter3D',
      data: paretoData.value,
      symbolSize: 12,
      emphasis: {
        itemStyle: {
          borderColor: '#fff',
          borderWidth: 2
        }
      }
    }]
  });
};

watch(activeTab, () => renderCharts());

// --- 交互与生命周期 ---
const resetPage = () => {
  formData.mode = 'benchmark';
  formData.datasetId = 'mk01';
  curveData.value =[];
  ganttData.value = [];
  tableData.value = [];
  machineRisks.value = [];
  paretoData.value = [];
  if (curveChart) { curveChart.dispose(); curveChart = null; }
  if (ganttChart) { ganttChart.dispose(); ganttChart = null; }
  if (paretoChart) { paretoChart.dispose(); paretoChart = null; }
};

const exportChart = () => {
  let chart = null;
  if (activeTab.value === 'curve') chart = curveChart;
  else if (activeTab.value === 'gantt') chart = ganttChart;
  else if (activeTab.value === 'pareto') chart = paretoChart;

  if (chart) {
    const url = chart.getDataURL({type:'png', pixelRatio: 3, backgroundColor: '#fff'}); // 提高像素比出高清图
    const a = document.createElement('a');
    a.href = url; a.download = 'Schedule_Chart_HD.png'; a.click();
  } else {
    ElMessage.warning('当前标签页无可导出图表');
  }
};

const exportData = () => {
  const blob = new Blob([JSON.stringify(rawBackendData.value, null, 2)], {type: 'application/json'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = 'Schedule_Solution.json'; a.click();
};

const handleResize = () => {
  curveChart?.resize();
  ganttChart?.resize();
  paretoChart?.resize();
};

onMounted(() => window.addEventListener('resize', handleResize));
onUnmounted(() => {
  window.removeEventListener('resize', handleResize);
  if (curveChart) curveChart.dispose();
  if (ganttChart) ganttChart.dispose();
  if (paretoChart) paretoChart.dispose();
});

// Mock Data - 整体中风险示例：所有机器都有适度重叠（30-55%风险）
const getMockJson = async () => {
  return {
    "algorithm": "FBEA",
    "runtime_seconds": 2.14,
    "solutions":[{
      "makespan_c1": 42.0,
      "energy_c2": 1250.0,
      "utilization": 82.5,
      "gantt_operations":[
        // 机器1 - 2个任务，1.5h重叠/10h总时间=15% → 38%风险（中风险）
        // 任务1结束6.0，任务2开始4.5，重叠1.5h
        { "job_id": 1, "machine_id": 1, "start_time": [0.0, 0.5, 1.0], "completion_time": [3.5, 4.5, 6.0] },
        { "job_id": 7, "machine_id": 1, "start_time": [4.5, 5.0, 6.0], "completion_time": [8.0, 9.0, 10.0] },

        // 机器2 - 2个任务，1.2h重叠/10h总时间=12% → 30%风险（中风险边界）
        { "job_id": 2, "machine_id": 2, "start_time": [0.0, 0.0, 0.0], "completion_time": [3.0, 4.0, 5.0] },
        { "job_id": 8, "machine_id": 2, "start_time": [3.8, 4.5, 5.0], "completion_time": [7.0, 8.0, 9.0] },

        // 机器3 - 2个任务，2h重叠/10h总时间=20% → 50%风险（中风险）
        { "job_id": 3, "machine_id": 3, "start_time": [0.0, 0.5, 1.0], "completion_time": [4.0, 5.0, 6.0] },
        { "job_id": 9, "machine_id": 3, "start_time": [4.0, 5.0, 6.0], "completion_time": [8.0, 9.0, 10.0] },

        // 机器4 - 2个任务，1.8h重叠/10h总时间=18% → 45%风险（中风险）
        { "job_id": 4, "machine_id": 4, "start_time": [0.0, 1.0, 2.0], "completion_time": [4.0, 5.0, 6.0] },
        { "job_id": 10, "machine_id": 4, "start_time": [4.2, 5.0, 6.0], "completion_time": [8.0, 9.0, 10.0] },

        // 机器5 - 2个任务，1.6h重叠/10h总时间=16% → 40%风险（中风险）
        { "job_id": 5, "machine_id": 5, "start_time": [0.5, 0.5, 0.5], "completion_time": [3.5, 4.5, 5.5] },
        { "job_id": 11, "machine_id": 5, "start_time": [3.9, 4.5, 5.5], "completion_time": [8.0, 9.0, 10.0] },

        // 机器6 - 2个任务，2.2h重叠/11h总时间=20% → 50%风险（中风险）
        { "job_id": 6, "machine_id": 6, "start_time": [1.0, 1.5, 2.0], "completion_time": [4.5, 5.5, 6.5] },
        { "job_id": 12, "machine_id": 6, "start_time": [4.3, 5.0, 6.0], "completion_time": [9.0, 10.0, 11.0] }
      ]
    }]
  };
};
</script>

<style scoped>
/* ==================================
   全局与布局
   ================================== */
.app-container {
  width: 100vw;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: #f0f2f5; /* 更专业的仪表盘底层灰 */
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  overflow: hidden;
}

/* 顶部 Header */
.header {
  height: 56px;
  background: #1e293b; /* 科技深色顶栏 */
  color: #fff;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
  box-shadow: 0 1px 4px rgba(0,21,41,0.08);
  z-index: 10;
}
.header-left { display: flex; align-items: center; gap: 10px; }
.header-icon { font-size: 22px; color: #38bdf8; }
.header-left h1 { margin: 0; font-size: 18px; font-weight: 500; }
.version-tag { font-size: 10px; background: #38bdf8; color: #fff; padding: 2px 6px; border-radius: 4px; vertical-align: middle; margin-left: 8px;}
.header-actions { display: flex; gap: 12px; }

/* 主体拆分 */
.main-body {
  flex: 1;
  display: flex;
  overflow: hidden;
}

/* ==================================
   左侧边栏 (Sidebar)
   ================================== */
.sidebar {
  width: 300px;
  background: #fff;
  border-right: 1px solid #e2e8f0;
  display: flex;
  flex-direction: column;
  padding: 16px;
  gap: 16px;
  overflow-y: auto;
  box-shadow: 2px 0 8px rgba(0,0,0,0.02);
  z-index: 5;
}

.sidebar-card {
  background: #fff;
  border: 1px solid #f1f5f9;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.05);
}

.card-header {
  padding: 12px 16px;
  background: #f8fafc;
  border-bottom: 1px solid #e2e8f0;
  border-radius: 8px 8px 0 0;
  display: flex;
  align-items: center;
  gap: 8px;
}
.card-header i { color: #64748b; font-size: 16px; }
.card-header h3 { margin: 0; font-size: 14px; font-weight: 600; color: #334155; }

.param-form { padding: 16px; }
.full-width-radio :deep(.el-radio-button__inner) { width: 125px; } /* 让 Radio 刚好填满 */

.weight-desc {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  color: #94a3b8;
  margin-top: -8px;
}

.action-buttons { padding: 16px; display: flex; flex-direction: column; gap: 10px; }
.action-buttons .el-button { margin: 0; width: 100%; justify-content: center; }

/* ==================================
   右侧内容区 (Content Wrapper)
   ================================== */
.content-wrapper {
  flex: 1;
  display: flex;
  flex-direction: column;
  padding: 16px;
  gap: 16px;
  overflow: hidden;
}

/* KPI 面板 */
.kpi-dashboard {
  display: flex;
  gap: 16px;
  height: 80px;
  flex-shrink: 0;
}
.kpi-card {
  flex: 1;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.05);
  display: flex;
  align-items: center;
  padding: 0 20px;
  gap: 16px;
}
.kpi-icon {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 24px;
}
.kpi-icon.blue { background: #e0f2fe; color: #0284c7; }
.kpi-icon.green { background: #dcfce7; color: #16a34a; }
.kpi-icon.orange { background: #ffedd5; color: #ea580c; }
.kpi-icon.purple { background: #f3e8ff; color: #9333ea; }

.kpi-info { display: flex; flex-direction: column; }
.kpi-info .label { font-size: 12px; color: #64748b; margin-bottom: 4px; }
.kpi-info .value { font-size: 20px; font-weight: 700; color: #0f172a; }
.kpi-info .value small { font-size: 12px; font-weight: normal; color: #94a3b8; }

/* 风险评估面板 */
.risk-panel {
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.05);
  padding: 16px;
  flex-shrink: 0;
  max-height: 200px;
  overflow-y: auto;
}

.risk-header {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 600;
  color: #0f172a;
  margin-bottom: 12px;
  padding-bottom: 10px;
  border-bottom: 1px solid #e2e8f0;
}

.risk-header .el-icon {
  color: #e6a23c;
  font-size: 18px;
}

.risk-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 12px;
}

.risk-item {
  background: #f8fafc;
  border-radius: 6px;
  padding: 10px 12px;
  border: 1px solid #e2e8f0;
}

.risk-label {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 6px;
  font-size: 13px;
  color: #475569;
}

.risk-value {
  font-weight: 700;
  font-size: 14px;
}

.risk-value.low { color: #67C23A; }
.risk-value.medium { color: #E6A23C; }
.risk-value.high { color: #F56C6C; }

.risk-detail {
  display: flex;
  gap: 16px;
  margin-top: 6px;
  font-size: 11px;
  color: #94a3b8;
}

.risk-detail span {
  display: flex;
  align-items: center;
  gap: 4px;
}

/* 核心图表/表格区 */
.main-visual {
  flex: 1;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.05);
  overflow: hidden;
  display: flex;
  flex-direction: column;
}
.custom-tabs { height: 100%; display: flex; flex-direction: column; }
:deep(.el-tabs__header) { margin-bottom: 0; background: #fafafa; border-bottom: 1px solid #e2e8f0; padding: 0 10px; }
:deep(.el-tabs__content) { flex: 1; padding: 0; height: 0; }
:deep(.el-tab-pane) { height: 100%; width: 100%; }

.chart-box, .table-box { width: 100%; height: 100%; position: relative; }
.chart-empty {
  position: absolute; inset: 0;
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  color: #cbd5e1;
}
.empty-icon { font-size: 64px; margin-bottom: 16px; }

/* 表格定制 */
.table-box { padding: 16px; box-sizing: border-box; }
.time-text { font-family: monospace; color: #64748b; }
.time-text.core { color: #0f172a; font-weight: bold; }

/* ==================================
   底部状态栏 (Footer)
   ================================== */
.footer-bar {
  height: 28px;
  background: #e2e8f0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 16px;
  font-size: 11px;
  color: #475569;
}
.footer-left { display: flex; align-items: center; gap: 4px; font-weight: 500;}
.footer-right { display: flex; align-items: center; gap: 8px; }
</style>