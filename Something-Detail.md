```Java
// 1. 单行注释的双斜线与右侧的注释内容之间保留一个空格
// 2. 为每一个方法设置合适的访问权限，秉持最小原则，例如：仅在本类中使用的方法，一定置为私有
// 3. 数组、集合的命名统一使用标准的名词复数，不必以诸如 fooArr、fooList 这种形式去标明其类型
private Map<String, Object> getRiskLevelDonutChartData(List<IaDiscoveryModel> discoveries) {

    // 4. 判空操作全部借由工具类完成
    if (CollectionUtils.isEmpty(discoveries)) {

        // 5. 尽可能的使用 if-return 结构代替 if-else，以减少代码的层级复杂度
        return null;
    }

    // 6. 缓存将在下文中多次使用的变量，避免重复方法调用造成无谓的性能损耗，并且，建议将此类变量声明为 final
    final int discoveryCount = discoveries.size();

    // 7. 在实例化集合的同时为其指定合适的初始容量，以避免在后续的 add / put 过程中发生不必要的扩容
    List<IaDiscoveryModel> lowRiskDiscoveries = new ArrayList<IaDiscoveryModel>(discoveryCount);
    List<IaDiscoveryModel> middleRiskDiscoveries = new ArrayList<IaDiscoveryModel>(discoveryCount);
    List<IaDiscoveryModel> highRiskDiscoveries = new ArrayList<IaDiscoveryModel>(discoveryCount);

    // 8. 针对不同的集合选择不同的遍历方式，例如：在 JDK 1.7 环境下遍历一个 ArrayList，for 的性能会全面超越 foreach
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