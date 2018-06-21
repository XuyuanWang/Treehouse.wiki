```Java
/**
 * @see IaDiscoveryComponent#getRiskLevelDonutChartData(java.util.List)
 */
@Override
public Map<String, Object> getRiskLevelDonutChartData(List<IaDiscoveryModel> discoveries) {
    if (CollectionUtils.isEmpty(discoveries)) {
        return null;
    }

    // 审计发现个数
    final int discoveryCount = discoveries.size();

    // 低风险的审计发现
    List<IaDiscoveryModel> lowRiskDiscoveries = new ArrayList<IaDiscoveryModel>(discoveryCount);
    // 中风险的审计发现
    List<IaDiscoveryModel> middleRiskDiscoveries = new ArrayList<IaDiscoveryModel>(discoveryCount);
    // 高风险的审计发现
    List<IaDiscoveryModel> highRiskDiscoveries = new ArrayList<IaDiscoveryModel>(discoveryCount);

    for (int i = 0; i < discoveryCount; i++) {
        IaDiscoveryModel discovery = discoveries.get(i);

        RiskLevelCommonEnum riskLevel = RiskLevelCommonEnum.getByCode(discovery.getRiskLevel());
        switch (riskLevel) {
            // 低风险
            case LOW_RISK:
                lowRiskDiscoveries.add(discovery);
                break;
            // 中风险
            case MIDDLE_RISK:
                middleRiskDiscoveries.add(discovery);
                break;
            // 高风险
            case HIGH_RISK:
                highRiskDiscoveries.add(discovery);
                break;
            default:
                break;
        }
    }

    // 数据组装
    Map<String, Object> riskLevelDonutChartData = new HashMap<String, Object>(4);
    riskLevelDonutChartData.put("lowRiskCount", lowRiskDiscoveries.size());
    riskLevelDonutChartData.put("middleRiskCount", middleRiskDiscoveries.size());
    riskLevelDonutChartData.put("highRiskCount", highRiskDiscoveries.size());
    return riskLevelDonutChartData;
}