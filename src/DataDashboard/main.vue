<template>
  <div :class="$style['dashboard-container']">
    <div :class="$style['dashboard-header']">
      <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/89P3R6SXqTgAAAAAQPAAAAgAejH3AQBr/original" :class="$style['logo-image']" />
      <div :class="$style['data-summary']">
        <span :class="$style['total-data-count']">
          835,284
        </span>
        <span :class="$style['data-label']">
          数据总量
        </span>
      </div>
      <span :class="$style['unit-label']">
        条
      </span>
      <div :class="$style['divider']" />
      <div :class="$style['storage-info']">
        <div :class="$style['storage-size']">
          <span :class="$style['storage-value']">
            1.0
          </span>
          <span :class="$style['storage-unit']">
            MB
          </span>
        </div>
        <span :class="$style['storage-label']">
          数据存储
        </span>
      </div>
      <div :class="$style['divider']" />
      <div :class="$style['asset-info']">
        <span :class="$style['asset-count']">
          10个
        </span>
        <span :class="$style['asset-label']">
          资产总量
        </span>
      </div>
      <div :class="$style['divider']" />
      <div :class="$style['asset-info']">
        <span :class="$style['task-count']">
          <span :class="$style['task-number']">
            18
          </span>
          <span :class="$style['task-unit']">
            个
          </span>
        </span>
        <span :class="$style['task-label']">
          数据治理任务
        </span>
      </div>
      <div :class="$style['divider']" />
      <div :class="$style['governance-info']">
        <div :class="$style['governance-size']">
          <span :class="$style['governance-value']">
            10.0
          </span>
          <span :class="$style['governance-unit']">
            MB
          </span>
        </div>
        <span :class="$style['governance-label']">
          治理数据量
        </span>
      </div>
    </div>
    <div :class="$style['dashboard-content']">
      <div :class="$style['content-container']">
        <div :class="$style['institution-box']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/MCTGRKvtI3sAAAAAQBAAAAgAejH3AQBr/original" :class="$style['institution-icon']" />
        </div>
        <div :class="$style['research-institution']">
          <div :class="$style['institution-image-container']">
            <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/jbsASK8CJgcAAAAAQBAAAAgAejH3AQBr/original" :class="$style['institution-image']" />
          </div>
          <span :class="$style['institution-label']">
            科研机构964 家
          </span>
        </div>
        <div :class="$style['enterprise-box']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/VqJFQIHGLyoAAAAAPhAAAAgAejH3AQBr/original" :class="$style['enterprise-icon']" />
        </div>
        <div :class="$style['platform-box']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/qLBBRIedchwAAAAAQCAAAAgAejH3AQBr/original" :class="$style['platform-icon']" />
        </div>
        <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/-LDrQJQK25gAAAAAQCAAAAgAejH3AQBr/original" :class="$style['tech-icon']" />
        <span :class="$style['enterprise-label']">
          科技企业
        </span>
        <span :class="$style['enterprise-count']">
          14643 家
        </span>
        <span :class="$style['platform-label']">
          科技平台
        </span>
        <span :class="$style['platform-count']">
          276家
        </span>
        <span :class="$style['separator']">
          -
        </span>
        <span :class="$style['talent-label']">
          科技人才
        </span>
        <span :class="$style['talent-count']">
          281781人
        </span>
        <span :class="$style['project-label']">
          科技项目
        </span>
        <span :class="$style['project-count']">
          33382个
        </span>
        <div :class="$style['standard-box']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/ssZGSLf4Dk0AAAAAQCAAAAgAejH3AQBr/original" :class="$style['standard-icon']" />
        </div>
        <div :class="$style['policy-box']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/EaDjRYZ_eTEAAAAAQCAAAAgAejH3AQBr/original" :class="$style['policy-icon']" />
        </div>
        <div :class="$style['paper-box']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/4cbLSKlYKYQAAAAANeAAAAgAejH3AQBr/original" :class="$style['paper-icon']" />
        </div>
        <div :class="$style['park-box']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/dt7FTYPWS3oAAAAAQCAAAAgAejH3AQBr/original" :class="$style['park-icon']" />
        </div>
        <div :class="$style['reward-box']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/g6aZTYzF5CYAAAAAQCAAAAgAejH3AQBr/original" :class="$style['reward-icon']" />
        </div>
        <div :class="$style['incubator-box']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/lIAYSLQ7HooAAAAAQBAAAAgAejH3AQBr/original" :class="$style['incubator-icon']" />
        </div>
        <div :class="$style['space-box']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/Y8IxRZPM7BwAAAAAQCAAAAgAejH3AQBr/original" :class="$style['space-icon']" />
        </div>
        <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/6bhBSp_aLdUAAAAAQCAAAAgAejH3AQBr/original" :class="$style['instrument-icon']" />
        <span :class="$style['standard-text']">
          标准
        </span>
        <span :class="$style['policy-text']">
          政策
        </span>
        <span :class="$style['standard-count']">
          1037项
        </span>
        <span :class="$style['policy-count']">
          12 项
        </span>
        <span :class="$style['paper-count']">
          4028 篇
        </span>
        <span :class="$style['paper-text']">
          论文
        </span>
        <span :class="$style['park-text']">
          科技园区
        </span>
        <span :class="$style['park-count']">
          0个
        </span>
        <div :class="$style['equipment-box']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/foOPTIhSIOgAAAAAQBAAAAgAejH3AQBr/original" :class="$style['equipment-icon']" />
        </div>
        <span :class="$style['reward-text']">
          奖励
        </span>
        <span :class="$style['reward-count']">
          2942 项
        </span>
        <span :class="$style['incubator-text']">
          孵化器
        </span>
        <span :class="$style['incubator-count']">
          0个
        </span>
        <span :class="$style['instrument-text']">
          仪器
        </span>
        <span :class="$style['instrument-count']">
          14104台
        </span>
        <span :class="$style['space-text']">
          众创空间
        </span>
        <span :class="$style['space-count']">
          0个
        </span>
        <span :class="$style['patent-count']">
          482115个
        </span>
        <span :class="$style['patent-text']">
          专利
        </span>
        <div :class="$style['excel-container']">
          <span :class="$style['excel-name']">
            excel2
          </span>
          <span :class="$style['excel-count']">
            (88888)
          </span>
        </div>
        <div :class="$style['excel-container-secondary']">
          <div :class="$style['excel-inner']">
            <span :class="$style['excel-name']">
              excel3
            </span>
            <span :class="$style['excel-count']">
              (88888)
            </span>
          </div>
        </div>
        <div :class="$style['excel-container-primary']">
          <span :class="$style['excel-name']">
            excel1
          </span>
          <span :class="$style['excel-count']">
            (88888)
          </span>
        </div>
        <div :class="$style['expert-container']">
          <span :class="$style['expert-name']">
            专家库管理系统
          </span>
          <span :class="$style['expert-count']">
            （88888)
          </span>
        </div>
        <span :class="$style['original-entry-label']">
          原始入库
        </span>
        <span :class="$style['original-entry-label-secondary']">
          原始入库
        </span>
        <div :class="$style['data-flow-container']">
          <div :class="$style['patent-flow']">
            <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/KTO8SLffU4kAAAAAQDAAAAgAejH3AQBr/original" :class="$style['patent-icon']" />
            <span :class="$style['flow-label']">
              <span :class="$style['flow-type']">
                专利
              </span>
              <span :class="$style['flow-count']">
                （888)
              </span>
            </span>
          </div>
          <div :class="$style['reward-flow']">
            <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/DsUaR6CBNWcAAAAAQDAAAAgAejH3AQBr/original" :class="$style['reward-icon-secondary']" />
            <span :class="$style['flow-label']">
              <span :class="$style['flow-type']">
                奖励
              </span>
              <span :class="$style['flow-count']">
                （888）
              </span>
            </span>
          </div>
          <div :class="$style['equipment-flow']">
            <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/m3cjTKMuNMsAAAAAQDAAAAgAejH3AQBr/original" :class="$style['equipment-icon-secondary']" />
            <span :class="$style['flow-label']">
              <span :class="$style['flow-type']">
                仪器
              </span>
              <span :class="$style['flow-count']">
                （888)
              </span>
            </span>
          </div>
          <div :class="$style['policy-flow']">
            <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/1LFfT4B6rY8AAAAAQDAAAAgAejH3AQBr/original" :class="$style['policy-icon-secondary']" />
            <span :class="$style['flow-label']">
              <span :class="$style['flow-type']">
                政策
              </span>
              <span :class="$style['flow-count']">
                (888)
              </span>
            </span>
          </div>
        </div>
        <div :class="$style['data-chain-container']">
          <span :class="$style['chain-title']">
            数据流转链路
          </span>
        </div>
        <div :class="$style['raw-database-container']">
          <span :class="$style['database-name']">
            原始库
          </span>
          <span :class="$style['database-type']">
            Mysql
          </span>
          <span :class="$style['database-count']">
            (527387)
          </span>
        </div>
        <div :class="$style['talent-flow']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/AA_FSaz2dKIAAAAAQDAAAAgAejH3AQBr/original" :class="$style['talent-icon']" />
          <span :class="$style['flow-label']">
            <span :class="$style['flow-type']">
              人才
            </span>
            <span :class="$style['flow-count']">
              （888)
            </span>
          </span>
        </div>
        <div :class="$style['enterprise-flow']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/8DfORJjGds8AAAAAQDAAAAgAejH3AQBr/original" :class="$style['enterprise-icon-secondary']" />
          <span :class="$style['flow-label']">
            <span :class="$style['flow-type']">
              科技企业(
            </span>
            <span :class="$style['flow-count']">
              888)
            </span>
          </span>
        </div>
        <div :class="$style['institution-flow']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/4AQ2R6PfqWAAAAAAQDAAAAgAejH3AQBr/original" :class="$style['institution-icon-secondary']" />
          <div :class="$style['institution-flow-label']">
            <span :class="$style['flow-type']">
              科研机构(
            </span>
            <span :class="$style['flow-count']">
              888)
            </span>
          </div>
        </div>
        <div :class="$style['platform-flow']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/K2tNTZLv-I4AAAAAQDAAAAgAejH3AQBr/original" :class="$style['platform-icon-secondary']" />
          <span :class="$style['flow-label']">
            <span :class="$style['flow-type']">
              科技平台(
            </span>
            <span :class="$style['flow-count']">
              888)
            </span>
          </span>
        </div>
        <div :class="$style['project-flow']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/zDniQLqkIakAAAAAQDAAAAgAejH3AQBr/original" :class="$style['project-icon']" />
          <span :class="$style['flow-label']">
            <span :class="$style['flow-type']">
              项目
            </span>
            <span :class="$style['flow-count']">
              (888)
            </span>
          </span>
        </div>
        <span :class="$style['data-governance-label']">
          数据治理
        </span>
        <div :class="$style['resource-database-container']">
          <span :class="$style['database-name']">
            资源库
          </span>
          <span :class="$style['database-type']">
            Mysql
          </span>
          <span :class="$style['database-count']">
            (23456)
          </span>
        </div>
        <div :class="$style['deepseek-container']">
          <span :class="$style['deepseek-label']">
            Deepseek
          </span>
        </div>
        <div :class="$style['output-theme-container']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/mNI3S6HNOOEAAAAAQDAAAAgAejH3AQBr/original" :class="$style['output-icon']" />
          <span :class="$style['flow-label']">
            <span :class="$style['flow-type']">
              科技产出主题库
            </span>
            <span :class="$style['flow-count']">
              (888)
            </span>
          </span>
        </div>
        <div :class="$style['project-theme-container']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/hFNCR4AcGV0AAAAAQDAAAAgAejH3AQBr/original" :class="$style['project-icon-secondary']" />
          <span :class="$style['flow-label']">
            <span :class="$style['flow-type']">
              科技项目主题库
            </span>
            <span :class="$style['flow-count']">
              (888）
            </span>
          </span>
        </div>
        <div :class="$style['platform-theme-container']">
          <div :class="$style['platform-theme-inner']">
            <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/RMSeQZ76HqAAAAAAQDAAAAgAejH3AQBr/original" :class="$style['platform-icon-tertiary']" />
            <span :class="$style['flow-label']">
              <span :class="$style['flow-type']">
                科技平台主题库
              </span>
              <span :class="$style['flow-count']">
                （888）
              </span>
            </span>
          </div>
          <div :class="$style['institution-theme-container']">
            <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/IcQtS7kWAkMAAAAAQDAAAAgAejH3AQBr/original" :class="$style['institution-icon-tertiary']" />
            <span :class="$style['flow-label']">
              <span :class="$style['flow-type']">
                科研机构主题库
              </span>
              <span :class="$style['flow-count']">
                (888)
              </span>
            </span>
          </div>
        </div>
        <div :class="$style['talent-theme-container']">
          <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/SeHYQoJG-asAAAAAQDAAAAgAejH3AQBr/original" :class="$style['talent-icon-secondary']" />
          <span :class="$style['flow-label']">
            <span :class="$style['flow-type']">
              科技人才主题库
            </span>
            <span :class="$style['flow-count']">
              (888)
            </span>
          </span>
        </div>
        <div :class="$style['theme-database-container']">
          <span :class="$style['database-name']">
            主题库
          </span>
          <span :class="$style['database-type']">
            Mysql
          </span>
          <span :class="$style['database-count']">
            (56576)
          </span>
        </div>
        <div :class="$style['search-database-container']">
          <div :class="$style['search-database-inner']">
            <span :class="$style['database-name']">
              科技资源检索库Mysql
            </span>
            <span :class="$style['database-count']">
              (34378)
            </span>
          </div>
        </div>
        <span :class="$style['sync-label']">
          定时同步
        </span>
        <span :class="$style['sync-label-secondary']">
          定时同步
        </span>
        <div :class="$style['search-engine-container']">
          <span :class="$style['database-name']">
            搜索引擎
          </span>
          <span :class="$style['database-type']">
            Elasticsearch
          </span>
          <span :class="$style['database-count']">
            (888)
          </span>
        </div>
        <div :class="$style['expert-database-container']">
          <span :class="$style['database-name']">
            专家管理库
          </span>
          <span :class="$style['database-type']">
            Mysql
          </span>
          <span :class="$style['database-count']">
            (7835)
          </span>
        </div>
        <ElButton size="large" round="round" :class="$style['graph-button']">
          <div :class="$style['button-content']">
            <span :class="$style['graph-label']">
              图谱
            </span>
            <span :class="$style['graph-name']">
              Hugraph
            </span>
            <span :class="$style['graph-count']">
              (888)
            </span>
          </div>
        </ElButton>
        <div :class="$style['statistics-database-container']">
          <div :class="$style['statistics-database-inner']">
            <span :class="$style['database-name']">
              统计分析库Clickhouse
            </span>
            <span :class="$style['database-count']">
              (7854)
            </span>
          </div>
        </div>
        <ElButton size="large" round="round" :class="$style['profile-button']">
          <div :class="$style['button-content']">
            <span :class="$style['profile-label']">
              人才画像库Hbase
            </span>
            <span :class="$style['profile-count']">
              （888)
            </span>
          </div>
        </ElButton>
      </div>
      <div :class="$style['database-summary-container']">
        <span :class="$style['database-title-first']">
          数
        </span>
        <span :class="$style['database-title-second']">
          库
        </span>
        <div :class="$style['database-list']">
          <div :class="$style['database-item']">
            <div :class="$style['database-item-content']">
              <span :class="$style['database-name']">
                原始库
              </span>
              <span :class="$style['database-count']">
                13个
              </span>
            </div>
            <div :class="$style['database-icon-container']">
              <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/4YoUQIIJU1IAAAAAQCAAAAgAejH3AQBr/original" :class="$style['database-icon']" />
            </div>
          </div>
          <div :class="$style['database-item']">
            <div :class="$style['database-item-content']">
              <span :class="$style['database-name']">
                资源库
              </span>
              <span :class="$style['database-count']">
                1个
              </span>
            </div>
            <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/11xzQYUOrL4AAAAAQDAAAAgAejH3AQBr/original" :class="$style['resource-icon']" />
          </div>
          <div :class="$style['database-item']">
            <div :class="$style['database-item-content']">
              <span :class="$style['database-name']">
                主题库
              </span>
              <span :class="$style['database-count']">
                5个
              </span>
            </div>
            <div :class="$style['database-icon-container']">
              <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/WsixSJQTXMIAAAAAQCAAAAgAejH3AQBr/original" :class="$style['theme-icon']" />
            </div>
          </div>
          <div :class="$style['database-item']">
            <div :class="$style['database-item-content']">
              <span :class="$style['database-name']">
                专题库
              </span>
              <span :class="$style['database-count']">
                3个
              </span>
            </div>
            <div :class="$style['database-icon-container']">
              <img src="https://mdn.alipayobjects.com/fecodex_image/afts/img/m3dRT4MHJw8AAAAAOEAAAAgAejH3AQBr/original" :class="$style['special-icon']" />
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>

export default {

};
</script>

<style module>
.dashboard-container {
  background-image: url("https://mdn.alipayobjects.com/fecodex_image/afts/img/4OjUS7TSVPUAAAAAgBAAAAgAejH3AQBr/original");
  background-size: cover;
  width: 1183px;
  display: flex;
  flex-direction: column;
  padding: 15px 68px 40px 34px;
}

.dashboard-header {
  margin-left: 40px;
  margin-right: 28px;
  display: flex;
  flex-direction: row;
}

.logo-image {
  flex-shrink: 0;
  border-radius: 3px;
  width: 66px;
  height: 68px;
  align-self: center;
}

.data-summary {
  margin-left: 5px;
  align-self: center;
  display: flex;
  flex-direction: column;
}

.total-data-count {
  color: #060000;
  font-size: 24px;
  white-space: nowrap;
}

.data-label {
  color: #060000;
  font-size: 14px;
  margin-top: 2px;
  margin-left: 2px;
}

.unit-label {
  color: #060000;
  font-size: 20px;
  margin-left: 2px;
  align-self: flex-start;
  margin-top: 14px;
  white-space: nowrap;
}

.divider {
  background-color: #0089f8;
  width: 1px;
  margin-left: 28px;
  height: 50px;
  align-self: center;
}

.storage-info {
  margin-left: 110px;
  align-self: center;
  display: flex;
  flex-direction: column;
}

.storage-size {
  margin-left: 2px;
  display: flex;
  flex-direction: row;
  align-items: baseline;
}

.storage-value {
  color: #292826;
  font-size: 22px;
  white-space: nowrap;
}

.storage-unit {
  color: #090000;
  font-size: 14px;
  margin-left: 2px;
  white-space: nowrap;
}

.storage-label {
  color: #0c0000;
  font-size: 14px;
  margin-top: 2px;
  white-space: nowrap;
}

.asset-info {
  margin-left: 96px;
  align-self: center;
  display: flex;
  flex-direction: column;
}

.asset-count {
  color: #140000;
  font-size: 24px;
  margin-left: 2px;
}

.asset-label {
  color: #140000;
  font-size: 14px;
  margin-top: 2px;
  white-space: nowrap;
}

.task-count {
  font-size: 24px;
  margin-left: 2px;
}

.task-number {
  color: #24221e;
}

.task-unit {
  color: #060000;
}

.task-label {
  color: #0d0000;
  font-size: 14px;
  margin-top: 2px;
  white-space: nowrap;
}

.governance-info {
  margin-left: 100px;
  align-self: center;
  display: flex;
  flex-direction: column;
}

.governance-value {
  color: #060000;
  font-size: 22px;
  white-space: nowrap;
}

.governance-unit {
  color: #060000;
  font-size: 14px;
  margin-left: 2px;
  white-space: nowrap;
}

.governance-label {
  color: #060000;
  font-size: 14px;
  margin-top: 2px;
  white-space: nowrap;
}

.dashboard-content {
  margin-top: 22px;
  display: flex;
  flex-direction: row;
  justify-content: space-between;
}

.content-container {
  align-self: center;
  position: relative;
  min-height: 482px;
  min-width: 962px;
}

.institution-box {
  border-radius: 10px;
  background-color: #487fec;
  border-color: #81a9f3;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  width: 35px;
  height: 34px;
  left: 0px;
  top: 196px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 8px 8px 6px 6px;
}

.institution-icon {
  border-radius: 2px;
  flex-shrink: 0;
  width: 18px;
  height: 20px;
}

.research-institution {
  position: absolute;
  left: 0px;
  right: 872px;
  bottom: 196px;
  display: flex;
  flex-direction: row;
  align-items: center;
}

.institution-image-container {
  border-radius: 9px;
  background-color: #487fec;
  border-color: #95baf6;
  border-style: dashed;
  border-width: 1px;
  width: 35px;
  height: 34px;
  padding-top: 6px;
  padding-bottom: 6px;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: row;
}

.institution-image {
  border-radius: 6px;
  flex-shrink: 0;
  width: 20px;
  height: 20px;
}

.institution-label {
  color: #060000;
  font-size: 10px;
  max-width: 48px;
  margin-left: 6px;
}

.enterprise-box {
  border-radius: 8px;
  background-color: #487fec;
  border-color: #e3ecfd;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  width: 36px;
  height: 34px;
  left: 6px;
  bottom: 142px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 8px 8px 6px 8px;
}

.enterprise-icon {
  border-radius: 2px;
  flex-shrink: 0;
  width: 20px;
  height: 20px;
}

.platform-box {
  border-radius: 7px;
  background-color: #487fec;
  border-color: #81a9f3;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  width: 32px;
  height: 32px;
  left: 14px;
  top: 142px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 6px 6px 6px 6px;
}

.platform-icon {
  border-radius: 5px;
  flex-shrink: 0;
  width: 20px;
  height: 20px;
}

.tech-icon {
  border-radius: 3px;
  flex-shrink: 0;
  position: absolute;
  width: 32px;
  height: 32px;
  left: 18px;
  bottom: 86px;
}

.enterprise-label {
  color: #060000;
  font-size: 10px;
  position: absolute;
  left: 42px;
  top: 196px;
  white-space: nowrap;
}

.enterprise-count {
  color: #060000;
  font-size: 14px;
  position: absolute;
  left: 42px;
  top: 50%;
  transform: translateY(-50%);
  white-space: nowrap;
}

.platform-label {
  color: #060000;
  font-size: 10px;
  position: absolute;
  left: 48px;
  bottom: 160px;
  white-space: nowrap;
}

.platform-count {
  color: #060000;
  font-size: 14px;
  position: absolute;
  left: 48px;
  bottom: 136px;
  white-space: nowrap;
}

.separator {
  color: #e8f3ff;
  font-size: 28px;
  position: absolute;
  left: 54px;
  bottom: 0px;
  white-space: nowrap;
}

.talent-label {
  color: #060000;
  font-size: 10px;
  position: absolute;
  left: 55px;
  top: 140px;
  white-space: nowrap;
}

.talent-count {
  color: #060000;
  font-size: 14px;
  position: absolute;
  left: 56px;
  top: 158px;
  white-space: nowrap;
}

.project-label {
  color: #060000;
  font-size: 10px;
  position: absolute;
  left: 60px;
  bottom: 104px;
  white-space: nowrap;
}

.project-count {
  color: #060000;
  font-size: 14px;
  position: absolute;
  left: 60px;
  bottom: 80px;
  white-space: nowrap;
}

.standard-box {
  border-radius: 7px;
  background-color: #487fec;
  border-color: #95baf6;
  border-style: dashed;
  border-width: 1px;
  position: absolute;
  width: 35px;
  height: 32px;
  left: 106px;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 8px 8px 6px 8px;
}

.standard-icon {
  border-radius: 2px;
  flex-shrink: 0;
  width: 18px;
  height: 18px;
}

.policy-box {
  border-radius: 9px;
  background-color: #487fec;
  border-color: #8bb1f4;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  width: 35px;
  height: 34px;
  left: 106px;
  bottom: 162px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 8px 8px 8px 8px;
}

.policy-icon {
  border-radius: 2px;
  flex-shrink: 0;
  width: 18px;
  height: 18px;
}

.paper-box {
  border-radius: 7px;
  background-color: #487fec;
  border-color: #c9d7f9;
  border-style: dashed;
  border-width: 1px;
  position: absolute;
  width: 34px;
  height: 32px;
  left: 110px;
  top: 182px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 8px 8px 6px 8px;
}

.paper-icon {
  border-radius: 2px;
  flex-shrink: 0;
  width: 18px;
  height: 18px;
}

.park-box {
  border-radius: 7px;
  background-color: #487fec;
  border-color: #bfd2f9;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  width: 35px;
  height: 34px;
  left: 112px;
  bottom: 110px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 8px 8px 6px 8px;
}

.park-icon {
  border-radius: 2px;
  flex-shrink: 0;
  width: 18px;
  height: 18px;
}

.reward-box {
  border-radius: 7px;
  background-color: #487fec;
  border-color: #95baf6;
  border-style: dashed;
  border-width: 1px;
  position: absolute;
  width: 34px;
  height: 34px;
  left: 120px;
  top: 132px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 6px 8px 8px 6px;
}

.reward-icon {
  border-radius: 2px;
  flex-shrink: 0;
  width: 18px;
  height: 18px;
}

.incubator-box {
  border-radius: 9px;
  background-color: #487fec;
  border-color: #bfd2f9;
  border-style: dashed;
  border-width: 1px;
  position: absolute;
  width: 35px;
  height: 35px;
  left: 126px;
  bottom: 58px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 8px 8px 8px 8px;
}

.incubator-icon {
  border-radius: 2px;
  flex-shrink: 0;
  width: 16px;
  height: 18px;
}

.space-box {
  border-radius: 9px;
  background-color: #487fec;
  border-color: #ccddf3;
  border-style: dashed;
  border-width: 1px;
  position: absolute;
  width: 34px;
  height: 32px;
  left: 132px;
  top: 80px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 6px 8px 6px 8px;
}

.space-icon {
  border-radius: 2px;
  flex-shrink: 0;
  width: 18px;
  height: 18px;
}

.instrument-icon {
  border-radius: 4px;
  flex-shrink: 0;
  position: absolute;
  width: 34px;
  height: 34px;
  left: 148px;
  bottom: 8px;
}

.standard-text {
  color: #060000;
  font-size: 10px;
  position: absolute;
  left: 148px;
  top: 50%;
  transform: translateY(-50%);
  white-space: nowrap;
}

.policy-text {
  color: #060000;
  font-size: 10px;
  position: absolute;
  left: 148px;
  bottom: 180px;
  white-space: nowrap;
}

.standard-count {
  color: #060000;
  font-size: 14px;
  position: absolute;
  left: 148px;
  bottom: 210px;
  white-space: nowrap;
}

.policy-count {
  color: #060000;
  font-size: 14px;
  position: absolute;
  left: 148px;
  bottom: 158px;
  white-space: nowrap;
}

.paper-count {
  color: #060000;
  font-size: 10px;
  position: absolute;
  left: 152px;
  top: 200px;
  white-space: nowrap;
}

.paper-text {
  color: #060000;
  font-size: 10px;
  position: absolute;
  left: 152px;
  top: 182px;
  white-space: nowrap;
}

.park-text {
  color: #060000;
  font-size: 10px;
  position: absolute;
  left: 155px;
  bottom: 132px;
  white-space: nowrap;
}

.park-count {
  color: #060000;
  font-size: 14px;
  position: absolute;
  left: 155px;
  bottom: 108px;
  white-space: nowrap;
}

.equipment-box {
  border-radius: 7px;
  background-color: #487fec;
  border-color: #d6e2fc;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  width: 35px;
  height: 34px;
  left: 158px;
  top: 26px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 8px 8px 6px 8px;
}

.equipment-icon {
  border-radius: 2px;
  flex-shrink: 0;
  width: 18px;
  height: 18px;
}

.reward-text {
  color: #060000;
  font-size: 10px;
  position: absolute;
  left: 162px;
  top: 130px;
  white-space: nowrap;
}

.reward-count {
  color: #060000;
  font-size: 14px;
  position: absolute;
  left: 162px;
  top: 148px;
  white-space: nowrap;
}

.incubator-text {
  color: #060000;
  font-size: 10px;
  position: absolute;
  left: 170px;
  bottom: 80px;
  white-space: nowrap;
}

.incubator-count {
  color: #060000;
  font-size: 14px;
  position: absolute;
  left: 170px;
  bottom: 56px;
  white-space: nowrap;
}

.instrument-text {
  color: #060000;
  font-size: 10px;
  position: absolute;
  left: 174px;
  top: 78px;
  white-space: nowrap;
}

.instrument-count {
  color: #060000;
  font-size: 14px;
  position: absolute;
  left: 175px;
  top: 95px;
  white-space: nowrap;
}

.space-text {
  color: #140000;
  font-size: 10px;
  position: absolute;
  left: 190px;
  bottom: 28px;
  white-space: nowrap;
}

.space-count {
  color: #090000;
  font-size: 14px;
  position: absolute;
  left: 190px;
  bottom: 5px;
  white-space: nowrap;
}

.patent-count {
  color: #060000;
  font-size: 14px;
  position: absolute;
  left: 200px;
  top: 44px;
  white-space: nowrap;
}

.patent-text {
  color: #060000;
  font-size: 10px;
  position: absolute;
  left: 200px;
  top: 26px;
  white-space: nowrap;
}

.excel-container {
  border-radius: 16px;
  background-color: #d7e7ff;
  border-color: #d8e2f6;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  left: 224px;
  bottom: 214px;
  top: 236px;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 4px 14px 2px 16px;
}

.excel-name {
  color: #46423c;
  font-size: 10px;
  white-space: nowrap;
}

.excel-count {
  color: #fe0000;
  font-size: 9px;
  margin-top: 2px;
  white-space: nowrap;
}

.excel-container-secondary {
  border-radius: 15px;
  background-color: #d7e7ff;
  border-color: #d8e2f6;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  left: 230px;
  bottom: 118px;
  padding: 4px 14px 2px 16px;
}

.excel-inner {
  margin-left: 2px;
  position: relative;
  min-height: 25px;
  min-width: 32px;
}

.excel-container-primary {
  border-radius: 15px;
  background-color: #d7e7ff;
  border-color: #c7d2e3;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  left: 252px;
  top: 126px;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 4px 12px 4px 16px;
}

.excel-container-primary .excel-name {
  color: #525150;
  font-size: 9px;
  white-space: nowrap;
}

.excel-container-primary .excel-count {
  color: #fe0000;
  font-size: 9px;
  margin-top: 2px;
  white-space: nowrap;
}

.expert-container {
  border-radius: 17px;
  background-color: #ffffff;
  border-color: #ccddf3;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  left: 258px;
  bottom: 26px;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 6px 8px 2px 8px;
}

.expert-name {
  color: #2d2616;
  font-size: 10px;
  white-space: nowrap;
}

.expert-count {
  color: #fd0000;
  font-size: 9px;
  margin-top: 2px;
}

.original-entry-label {
  color: #003cfe;
  font-size: 10px;
  position: absolute;
  left: 308px;
  top: 186px;
  white-space: nowrap;
}

.original-entry-label-secondary {
  color: #0000fe;
  font-size: 9px;
  position: absolute;
  left: 320px;
  top: 50%;
  transform: translateY(-50%);
}

.data-flow-container {
  position: absolute;
  left: 334px;
  bottom: 64px;
  display: flex;
  flex-direction: column;
}

.patent-flow {
  border-radius: 15px;
  background-color: #ffffff;
  border-color: #ccdffd;
  border-style: solid;
  border-width: 1px;
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 4px 5px 4px 5px;
}

.patent-icon {
  border-radius: 11px;
  flex-shrink: 0;
  width: 22px;
  height: 20px;
}

.flow-label {
  margin-left: 4px;
  white-space: nowrap;
}

.flow-type {
  color: #060000;
  font-size: 9px;
}

.flow-count {
  color: #fe0000;
  font-size: 10px;
}

.reward-flow {
  margin-top: 10px;
  align-self: center;
  display: flex;
  flex-direction: row;
  align-items: center;
}

.reward-icon-secondary {
  border-radius: 11px;
  flex-shrink: 0;
  width: 22px;
  height: 22px;
}

.equipment-flow {
  border-radius: 14px;
  background-color: #d7e7ff;
  margin-top: 10px;
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 5px 5px 2px 5px;
}

.equipment-icon-secondary {
  border-radius: 11px;
  flex-shrink: 0;
  width: 22px;
  height: 22px;
}

.policy-flow {
  border-radius: 15px;
  background-color: #d7e7ff;
  margin-top: 6px;
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 4px 6px 4px 6px;
}

.policy-icon-secondary {
  border-radius: 11px;
  flex-shrink: 0;
  width: 22px;
  height: 22px;
}

.data-chain-container {
  border-radius: 24px;
  background-color: #e0ebfd;
  border-color: #d3dff4;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  right: 198px;
  left: 398px;
  top: 0px;
  bottom: 435px;
  padding: 6px 110px 5px 110px;
}

.chain-title {
  color: #004bef;
  font-size: 24px;
  white-space: nowrap;
}

.raw-database-container {
  position: absolute;
  left: 422px;
  top: 185px;
  display: flex;
  flex-direction: column;
  gap: 2;
}

.database-name {
  color: #534c3f;
  font-size: 10px;
  margin-left: 2px;
  white-space: nowrap;
}

.database-type {
  color: #4a3e24;
  font-size: 10px;
  margin-left: 2px;
}

.database-count {
  color: #fe0000;
  font-size: 9px;
  white-space: nowrap;
}

.talent-flow {
  border-radius: 14px;
  background-color: #d7e7ff;
  border-color: #dbe8fb;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  right: 426px;
  left: 440px;
  bottom: 204px;
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 4px 18px 2px 5px;
}

.talent-icon {
  border-radius: 11px;
  flex-shrink: 0;
  width: 22px;
  height: 22px;
}

.enterprise-flow {
  border-radius: 15px;
  background-color: #ffffff;
  border-color: #dae7fa;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  right: 426px;
  left: 440px;
  bottom: 160px;
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 5px 4px 4px 5px;
}

.enterprise-icon-secondary {
  border-radius: 11px;
  flex-shrink: 0;
  width: 22px;
  height: 22px;
}

.institution-flow {
  border-radius: 15px;
  background-color: #d7e7ff;
  position: absolute;
  right: 426px;
  left: 440px;
  bottom: 118px;
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 4px 2px 4px 5px;
}

.institution-flow-label {
  margin-left: 4px;
  display: flex;
  flex-direction: row;
  align-items: center;
}

.institution-icon-secondary {
  border-radius: 12px;
  flex-shrink: 0;
  width: 22px;
  height: 22px;
}

.platform-flow {
  border-radius: 15px;
  background-color: #d7e7ff;
  position: absolute;
  right: 425px;
  left: 440px;
  bottom: 75px;
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 5px 4px 4px 4px;
}

.platform-icon-secondary {
  border-radius: 12px;
  flex-shrink: 0;
  width: 22px;
  height: 22px;
}

.project-flow {
  border-radius: 15px;
  background-color: #d7e7ff;
  position: absolute;
  right: 425px;
  left: 440px;
  bottom: 32px;
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 5px 15px 4px 5px;
}

.project-icon {
  border-radius: 11px;
  flex-shrink: 0;
  width: 22px;
  height: 22px;
}

.data-governance-label {
  color: #0038fe;
  font-size: 9px;
  position: absolute;
  right: 424px;
  top: 194px;
}

.resource-database-container {
  border-radius: 17px;
  background-color: #ffffff;
  border-color: #dbe8fb;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  right: 348px;
  bottom: 148px;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 4px 16px 2px 20px;
}

.deepseek-container {
  border-radius: 15px;
  background-color: #d7e7ff;
  border-color: #ccddf3;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  right: 310px;
  top: 125px;
  padding: 8px 10px 6px 12px;
}

.deepseek-label {
  color: #464137;
  font-size: 10px;
  margin-right: 2px;
  white-space: nowrap;
}

.output-theme-container {
  border-radius: 14px;
  background-color: #d7e7ff;
  border-color: #dbecfe;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  right: 162px;
  bottom: 72px;
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 4px 2px 2px 8px;
}

.output-icon {
  border-radius: 11px;
  flex-shrink: 0;
  width: 22px;
  height: 22px;
}

.project-theme-container {
  border-radius: 14px;
  background-color: #dbe8fb;
  border-color: #e3ecfd;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  right: 162px;
  bottom: 206px;
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 2px 5px 4px 5px;
}

.project-icon-secondary {
  border-radius: 11px;
  flex-shrink: 0;
  width: 22px;
  height: 22px;
}

.platform-theme-container {
  position: absolute;
  right: 162px;
  bottom: 102px;
  display: flex;
  flex-direction: column;
}

.platform-theme-inner {
  align-self: flex-start;
  margin-left: 5px;
  display: flex;
  flex-direction: row;
  align-items: center;
}

.institution-theme-container {
  border-radius: 16px;
  background-color: #ffffff;
  border-color: #e3ecfd;
  border-style: solid;
  border-width: 1px;
  margin-top: 6px;
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 5px 2px 5px 5px;
}

.institution-icon-tertiary {
  border-radius: 11px;
  flex-shrink: 0;
  width: 20px;
  height: 22px;
}

.talent-theme-container {
  border-radius: 14px;
  background-color: #d5e6ff;
  border-color: #d6e4fc;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  right: 162px;
  bottom: 172px;
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 4px 2px 2px 5px;
}

.theme-database-container {
  position: absolute;
  right: 248px;
  top: 184px;
  display: flex;
  flex-direction: column;
  gap: 2;
}

.search-database-container {
  border-radius: 18px;
  background-color: #d5e6ff;
  border-color: #d5e1f3;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  right: 130px;
  top: 160px;
  min-width: 92px;
  padding: 4px 8px 2px 8px;
}

.search-database-inner {
  margin-left: 2px;
  margin-right: 2px;
  margin-bottom: 2px;
  position: relative;
  min-height: 36px;
  min-width: 72px;
}

.sync-label {
  color: #002ffe;
  font-size: 9px;
  position: absolute;
  right: 136px;
  top: 50%;
  transform: translateY(-50%);
}

.sync-label-secondary {
  color: #003cfe;
  font-size: 9px;
  position: absolute;
  right: 114px;
  top: 124px;
}

.search-engine-container {
  border-radius: 18px;
  background-color: #d5e6ff;
  border-color: #dbe8fb;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  right: 48px;
  top: 45px;
  display: flex;
  flex-direction: column;
  gap: 2;
  padding: 2px 12px 2px 12px;
}

.expert-database-container {
  border-radius: 17px;
  background-color: #d5e6ff;
  border-color: #ccddf3;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  right: 60px;
  bottom: 10px;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 4px 8px 2px 8px;
}

.graph-button {
  background-color: #ecf3ff;
  color: #fe0000;
  font-size: 9px;
  border-color: #d4e3fa;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  height: 42px;
  right: 16px;
  top: 114px;
}

.button-content {
  display: flex;
  flex-direction: column;
}

.graph-label {
  color: #525150;
  font-size: 10px;
  align-self: flex-end;
}

.graph-name {
  color: #4c4841;
  font-size: 9px;
  margin-top: 4px;
}

.graph-count {
  color: #fe0000;
  font-size: 9px;
  margin-top: 2px;
  margin-left: 2px;
}

.statistics-database-container {
  border-radius: 18px;
  background-color: #ffffff;
  border-color: #ccddf3;
  border-style: solid;
  border-width: 1px;
  position: absolute;
  right: 22px;
  bottom: 120px;
  padding: 4px 8px 2px 10px;
}

.statistics-database-inner {
  margin-bottom: 2px;
  position: relative;
  min-height: 36px;
  min-width: 54px;
}

.profile-button {
  background-color: #ecf3ff;
  color: #fd0000;
  font-size: 9px;
  border-color: #d4e3fa;
  border-style: solid;
  border-width: 3px;
  position: absolute;
  height: 42px;
  left: 875px;
  right: 0px;
  top: 188px;
}

.profile-label {
  color: #4c4841;
  font-size: 10px;
  max-width: 52px;
}

.profile-count {
  color: #fd0000;
  font-size: 9px;
  margin-top: 2px;
  margin-left: 2px;
}

.database-summary-container {
  align-self: flex-start;
  margin-top: 34px;
  display: flex;
  flex-direction: column;
}

.database-title-first {
  color: #ffffff;
  font-size: 28px;
  margin-left: 6px;
}

.database-title-second {
  color: #ffffff;
  font-size: 28px;
  margin-top: 2px;
  align-self: center;
  margin-right: 6px;
}

.database-list {
  margin-top: 48px;
  display: flex;
  flex-direction: column;
  padding-left: 5px;
  padding-top: 2px;
  padding-right: 4px;
}

.database-item {
  align-self: center;
  display: flex;
  flex-direction: row;
  align-items: center;
}

.database-item-content {
  display: flex;
  flex-direction: row;
  align-items: center;
}

.database-item-content .database-name {
  color: #060000;
  font-size: 10px;
  white-space: nowrap;
}

.database-item-content .database-count {
  color: #060000;
  font-size: 14px;
  margin-top: 2px;
  margin-left: 8px;
}

.database-icon-container {
  border-radius: 9px;
  background-color: #487fec;
  border-color: #e3ecfd;
  border-style: solid;
  border-width: 1px;
  width: 34px;
  margin-left: 6px;
  height: 35px;
  padding-top: 8px;
  padding-bottom: 8px;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: row;
}

.database-icon {
  border-radius: 2px;
  flex-shrink: 0;
  width: 18px;
  height: 18px;
}

.database-item:nth-child(2) {
  margin-top: 18px;
  align-self: flex-start;
  margin-left: 4px;
  display: flex;
  flex-direction: row;
  align-items: center;
}

.database-item:nth-child(2) .database-count {
  color: #060000;
  font-size: 14px;
  margin-top: 2px;
  align-self: flex-end;
}

.resource-icon {
  border-radius: 6px;
  flex-shrink: 0;
  width: 32px;
  margin-left: 8px;
  height: 34px;
}

.database-item:nth-child(3) {
  margin-top: 20px;
  align-self: center;
  display: flex;
  flex-direction: row;
  align-items: center;
}

.database-item:nth-child(3) .database-icon-container {
  border-radius: 9px;
  background-color: #487fec;
  border-color: #b4c8f7;
  border-style: solid;
  border-width: 1px;
  width: 32px;
  margin-left: 6px;
  height: 34px;
  padding-top: 6px;
  padding-bottom: 6px;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: row;
}

.theme-icon {
  border-radius: 4px;
  flex-shrink: 0;
  width: 18px;
  height: 20px;
}

.database-item:nth-child(4) {
  margin-top: 18px;
  align-self: flex-start;
  display: flex;
  flex-direction: row;
  align-items: center;
}

.database-item:nth-child(4) .database-count {
  color: #060000;
  font-size: 10px;
  margin-top: 2px;
  align-self: flex-end;
}

.special-icon {
  border-radius: 2px;
  flex-shrink: 0;
  width: 18px;
  height: 18px;
}
</style>
