`
/**
  * 提取审计发现 ID 集合
     *
     * @param discoveries
     * @return
     */
    private List<String> getDiscoveryIds(List<IaDiscoveryModel> discoveries) {
        if (CollectionUtils.isEmpty(discoveries)) {
            return null;
        }

        final int discoveryCount = discoveries.size();

        List<String> discoveryIds = new ArrayList<String>(discoveryCount);
        for (int i = 0; i < discoveryCount; i++) {
            IaDiscoveryModel discovery = discoveries.get(i);
            discoveryIds.add(discovery.getId());
        }

        return discoveryIds;
    }
`