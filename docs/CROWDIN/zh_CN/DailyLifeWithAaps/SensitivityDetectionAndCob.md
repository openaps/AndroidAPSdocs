(Sensitivity-detection-and-COB-sensitivity-detection)=

# 灵敏度检测

## 灵敏度检测算法

**AAPS** 目前提供 3 种灵敏度检测模型：

* 灵敏度AAPS
* 灵敏度加权平均
* 灵敏度 Oref1

### 灵敏度AAPS

灵敏度的计算方法与 Oref1 相同，但您可以指定回看的时间范围。最小碳水吸收量根据首选项中设置的碳水最长吸收时间计算。

### 灵敏度加权平均

灵敏度按偏差的加权平均值计算。您可以指定回看的时间范围。越新的偏差权重越高。最小碳水吸收量根据首选项中设置的碳水最长吸收时间计算。这个算法跟随灵敏度变化最快。

(SensitivityDetectionAndCob-sensitivity-oref1)=

### 灵敏度 Oref1

灵敏度根据最近 8 小时的数据计算；如果上次更换输注部位不到 8 小时，则根据上次更换输注部位以来的数据计算。碳水化合物（如果还没有吸收完）会在首选项中指定的时间之后被截止。只有 Oref1 算法支持未报备进餐（UAM）。这意味着检测到 UAM 的时间段不计入灵敏度计算。所以，如果您使用 SMB 和 UAM，必须选择 Oref1 算法，它们才能正常工作。关于 UAM 的更多信息，请参见[微型大剂量（SMB）](#Open-APS-features-super-micro-bolus-smb)部分。

推荐使用 Oref1：它是唯一能检测 UAM 并与较新的算法 [OpenAPS SMB](#Open-APS-features-super-micro-bolus-smb) 一起工作的选项。

## 同时摄入的碳水化合物

当几餐重叠时，灵敏度 AAPS 和 WeightedAverage 算法与 Oref1 之间有明显的区别。

* Oref1 假定同一时间只有一餐在衰减：第一餐完全衰减后，第二餐才开始衰减。
* 灵敏度 AAPS 和 WeightedAverage 在您输入碳水化合物后会立即开始衰减。如果体内有不止一餐的碳水，最小碳水衰减量会根据进餐量和最长吸收时间进行调整。因此，与 Oref1 相比，最小吸收量会更高。