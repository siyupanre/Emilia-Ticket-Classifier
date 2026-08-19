# 爱蜜莉雅票根识别程序 V5 Fast

这是一个在 MATLAB 中运行的图片分类脚本，用于判断一批投票记录截图中是否出现爱蜜莉雅头像。

程序只判断“是否投了爱蜜莉雅”，不会读取 UID、不会进行 UID 去重，也不会识别票数。每张目标图片最终只会进入以下三个互斥分类之一：

- `确认有票`
- `确认无票`
- `需手动核查`

> 本程序适合作为批量初筛工具，不能保证完全代替人工判断。建议最终检查“需手动核查”文件夹，并对重要统计结果进行抽样复核。

## V5 Fast 的主要特点

- 使用预训练 ResNet-18 提取整张票根的深度图像特征。
- 使用线性 SVM 判断整张票根是否属于爱蜜莉雅类别。
- 同时进行头像模板匹配，搜索完整头像、头像上半部分和脸部。
- 使用 12 个匹配尺度，适应不同设备、分辨率和截图比例。
- 高分辨率图片会先缩小到最大 720 像素宽进行头像匹配，再把识别框映射回原图。
- 可使用 `parfor` 并行处理，默认请求 6 个 worker。
- 可使用 NVIDIA GPU 加速 ResNet-18 特征提取。
- 检查灰度变化、深色像素、颜色、纹理、边缘及中心区域，降低白色背景、白色方块和小型水印误报。
- 每次运行建立独立的时间戳结果目录，避免与上一次结果混合。
- 输出安全编号文件名，同时在 CSV 中保留原始文件相对路径。

## 功能限制

当前版本有以下限制：

- 不读取 UID。
- 不进行 UID 去重。
- 不读取“1票”“2票”等票数。
- 不根据图片文件名判断结果。
- 文件名不同但内容重复的截图仍会被当成多张图片。
- 损坏图片、下载不完整的图片或仅修改扩展名的伪 JPG/PNG 可能导致程序停止。
- 模型效果取决于参考头像、训练样本质量和目标截图与样本的相似程度。

## 软件和工具箱要求

必须安装：

1. MATLAB
2. Deep Learning Toolbox
3. Statistics and Machine Learning Toolbox
4. Image Processing Toolbox
5. Computer Vision Toolbox
6. Deep Learning Toolbox Model for ResNet-18 Network

可选安装：

- Parallel Computing Toolbox

没有 Parallel Computing Toolbox 时，程序会自动使用普通 `for` 循环，仍可运行，但头像匹配速度会明显降低。MATLAB GPU 计算通常也需要该工具箱。

在 MATLAB Command Window 中输入以下命令，可以检查环境：

```matlab
ver
which resnet18 -all
which gcp -all
which gpuDevice -all
```

如果 `resnet18` 不存在，请在 MATLAB 中打开：

```text
Home → Add-Ons → Get Add-Ons
```

搜索并安装：

```text
Deep Learning Toolbox Model for ResNet-18 Network
```

## 项目目录结构

将代码和数据整理成下面的结构：

```text
EmiliaVoting/
├─ emilia_ticket_classifier_v5_fast.m
├─ README.md
├─ reference/
│  └─ emilia_avatar.png
├─ sample/
│  ├─ emilia/
│  └─ not_emilia/
└─ target/
```

文件夹名称建议完全保持一致。

### `reference` 文件夹

将爱蜜莉雅参考图片放入：

```text
reference/emilia_avatar.png
```

当前默认参数假设参考图片是一张完整角色卡，并使用下面的归一化区域截取头像：

```matlab
referenceCropNormalized = [0.20, 0.06, 0.60, 0.57];
```

如果 `emilia_avatar.png` 已经只包含头像，应改为：

```matlab
referenceCropNormalized = [0, 0, 1, 1];
```

### `sample/emilia` 文件夹

放入人工确认含有爱蜜莉雅头像的完整票根。

### `sample/not_emilia` 文件夹

放入人工确认不含爱蜜莉雅头像的完整票根。

代码通过样本所在文件夹确定标签，不依赖文件名。样本可以使用中文、数字、空格或不规则文件名。

每类最低需要 2 张图片，但样本太少时模型通常不可靠。建议：

- 每类至少 20 张，条件允许时使用 50 张以上。
- 正负样本数量尽量接近。
- 包含不同分辨率、压缩程度、截图比例和头像大小。
- 正样本中加入小头像、模糊头像和只显示上半部分的困难图片。
- 负样本中加入白色水印、白色方块、其他白发角色和曾经被误判的图片。
- 不要加入标签不确定的图片。
- 不要使用程序输出的带彩色边框和文字的图片训练，应使用 `target` 中的原始图片。

人工复核后，可以把有代表性的困难原图加入对应的样本文件夹，再进行下一轮训练。无需把所有高度相似的图片全部加入。

### `target` 文件夹

放入本次需要分类的全部票根图片。代码会递归读取 `target` 的子文件夹。

支持以下扩展名：

```text
.jpg  .jpeg  .png  .bmp  .tif  .tiff  .gif
```

文件名不需要规律。中文、空格、括号和随机编号通常都可以正常读取。

> 不能只把 WebP、HEIC 或其他文件改名为 `.jpg`。扩展名与真实格式不一致时，MATLAB 可能报告 `Unable to determine the file format`。

## 运行前检查损坏图片

大量图片批处理前，建议先运行以下代码。它会列出所有无法由 MATLAB 读取的目标图片：

```matlab
targetFolder = fullfile(pwd, "target");

checkDS = imageDatastore(targetFolder, ...
    'IncludeSubfolders', true, ...
    'FileExtensions', { ...
        '.jpg', '.jpeg', '.png', '.bmp', ...
        '.tif', '.tiff', '.gif'});

badFiles = strings(0, 1);

fprintf("正在检查 %d 张图片...\n", numel(checkDS.Files));

for i = 1:numel(checkDS.Files)
    try
        imread(checkDS.Files{i});
    catch
        badFiles(end + 1, 1) = string(checkDS.Files{i}); %#ok<SAGROW>
    end
end

fprintf("无法读取的图片数量：%d\n", numel(badFiles));
disp(badFiles);
```

无法读取的图片应当：

1. 使用画图、Photoshop 等软件真正重新保存为 PNG 或 JPG；或者
2. 移出 `target` 及其所有子文件夹，单独人工核查。

仅修改文件扩展名不能修复格式问题。

## 运行程序

1. 打开 MATLAB。
2. 将 Current Folder 设置为 `EmiliaVoting` 项目根目录。
3. 确认代码文件名为：

```text
emilia_ticket_classifier_v5_fast.m
```

4. 在 Command Window 输入：

```matlab
clear functions
emilia_ticket_classifier_v5_fast
```

也可以在编辑器中打开代码并点击 `Run`。

程序开始时会显示类似信息：

```text
并行头像扫描：已启用（6 个 worker）
ResNet 执行环境：gpu
头像匹配最大工作宽度：720 像素
```

如果没有并行工具箱，则可能显示：

```text
并行头像扫描：未启用，将使用普通循环。
```

程序运行期间会依次完成：

1. 检查项目目录。
2. 从参考图片建立完整、上半部分和脸部三种头像模板。
3. 读取训练样本。
4. 使用 80% 样本训练临时模型，并用 20% 样本进行留出验证（每类至少 5 张时）。
5. 训练最终整票 SVM 分类器。
6. 使用训练图片自动校准头像匹配阈值。
7. 提取目标票根的 ResNet-18 特征。
8. 对目标图片进行多尺度头像搜索和质量检查。
9. 将整票模型与头像模板结果融合。
10. 写入三个互斥结果文件夹、CSV、模型和统计报告。

## 分类规则概览

程序综合两类判断：

1. **整票模型**：ResNet-18 特征加线性 SVM。
2. **头像模型**：完整头像、上半部分和脸部的多尺度模板匹配。

默认权重：

```matlab
templateWeight = 0.65;
ticketModelWeight = 0.35;
```

只有当多个条件同时明确支持正类时，图片才进入 `确认有票`；只有当整票模型和头像模型都明确支持负类时，图片才进入 `确认无票`；其他情况进入 `需手动核查`。

当前上传版本的确认阈值为：

```matlab
positiveConfirmationProbability = 0.64;
negativeConfirmationProbability = 0.36;
```

三个类别互斥且覆盖全部可读取的目标图片，每张图片只会写入一次。

## 输出结果

每次运行都会创建新的时间戳目录：

```text
result_v5_fast/
└─ YYYYMMDD_HHMMSS/
   ├─ 确认有票/
   ├─ 确认无票/
   ├─ 需手动核查/
   ├─ avatar_calibration_scores_v5_fast.csv
   ├─ classification_results_v5_fast.csv
   ├─ emilia_avatar_model_v5_fast.mat
   └─ summary_v5_fast.txt
```

分类图片会使用安全编号：

```text
ticket_0001.png
ticket_0002.png
...
```

原始文件名和输出文件名之间的对应关系保存在 `classification_results_v5_fast.csv` 中。

图片标记颜色：

- 绿色：确认有票。
- 红色：确认无票。
- 黄色：需手动核查。

### `summary_v5_fast.txt`

记录：

- 输入图片数。
- 确认有票数量。
- 确认无票数量。
- 需手动核查数量。
- 三类合计。
- 实际并行 worker 数量。
- ResNet 执行环境。
- 匹配最大工作宽度。
- 自动头像阈值。
- 训练头像平衡准确率。

### `classification_results_v5_fast.csv`

主要字段：

| 字段 | 含义 |
| --- | --- |
| `OriginalFile` | 原始图片相对于 `target` 的路径 |
| `OutputFile` | 分类结果图片的相对路径 |
| `Category` | 确认有票、确认无票或需手动核查 |
| `CombinedProbability` | 整票模型和头像模型的融合值 |
| `TicketModelProbability` | 整票 SVM 模型输出值 |
| `AvatarScore` | 经过质量调整的头像匹配分数 |
| `RawCorrelation` | 原始模板相关分数 |
| `AvatarTemplateUsed` | 最佳模板：`full`、`upper` 或 `face` |
| `CandidateQualityPassed` | 候选头像是否通过质量过滤 |
| `CandidateQualityScore` | 候选区域综合质量分数 |
| `CandidateGrayStd` | 候选区域灰度变化 |
| `CandidateDarkPixelFraction` | 候选区域深色像素比例 |
| `CandidateEdgeDensity` | 候选区域边缘密度 |
| `CandidateColorFraction` | 候选区域彩色像素比例 |
| `ModelsAgree` | 整票模型与头像模型是否方向一致 |

这些分数主要用于排查和排序，不应被理解为经过严格统计校准的真实概率。

## 默认速度设置

关键默认值：

| 参数 | 默认值 | 作用 |
| --- | ---: | --- |
| `numberOfTemplateScales` | 12 | 搜索的头像尺寸数量 |
| `candidatePeaksPerScale` | 3 | 每个模板和尺度最多检查的位置数 |
| `maximumMatchingImageWidth` | 720 | 头像匹配阶段最大工作宽度 |
| `requestedParallelWorkers` | 6 | 请求的并行 worker 数量 |
| `enableParallelProcessing` | `true` | 是否尝试使用 `parfor` |
| `enableGPUForResNet` | `true` | 是否尝试使用 GPU 提取深度特征 |

如果运行速度仍然很慢，可以尝试：

```matlab
maximumMatchingImageWidth = 600;
numberOfTemplateScales = 8;
```

这样会更快，但可能降低对极小头像或尺寸差异较大头像的识别能力，并使更多图片进入人工核查。

如果没有 Parallel Computing Toolbox，可设置：

```matlab
enableParallelProcessing = false;
enableGPUForResNet = false;
```

这可以避免反复显示相关警告，但不会提高速度。

## 减少“需手动核查”的方法

最安全的方法是增加经过人工确认的困难样本，而不是大幅降低确认阈值。

推荐流程：

1. 人工检查 `需手动核查` 中的图片。
2. 根据 CSV 的 `OriginalFile` 找到 `target` 中的原始图片。
3. 确认有爱蜜莉雅的原图加入 `sample/emilia`。
4. 确认没有爱蜜莉雅的原图加入 `sample/not_emilia`。
5. 优先选择小头像、半头像、模糊图、水印图以及模型意见冲突的图片。
6. 保持两类样本数量大致平衡。
7. 下一轮重新运行程序。

如果仍需放宽人工复查范围，应当小幅调整：

```matlab
positiveConfirmationProbability = 0.62;
negativeConfirmationProbability = 0.38;
```

阈值越接近 `0.50`，人工复查通常越少，但误判风险也越高。重要统计不建议仅靠降低阈值解决。

## 常见警告和错误

### `Classes are perfectly separated`

```text
Classes are perfectly separated. The optimal score-to-posterior
transformation is a step function.
```

这表示 SVM 在用于概率校准的数据上将两类完全分开，MATLAB 因此采用阶跃式概率转换。它不是训练失败，程序通常可以继续运行，但 `TicketModelProbability` 可能大量接近 0 或 1。样本较少或两类版式差异明显时更容易出现。

### `Undefined function 'gcp'`

```text
无法启动并行池，将使用普通循环
```

通常表示没有安装或授权 Parallel Computing Toolbox。程序会改用普通循环，但速度较慢。

### `GPU 特征提取失败，改用 CPU`

这条信息不一定表示显卡损坏。当前代码会捕获整个特征提取阶段的异常，因此损坏图片也可能被显示成 GPU 失败。应继续查看后面的原始错误。

如果错误中出现：

```text
Unable to determine the file format
```

问题是对应图片无法读取，而不是 GPU。请重新保存或移走该图片。

### `Unable to determine the file format`

对应文件可能：

- 已经损坏。
- 下载不完整或大小为 0。
- 实际为 WebP、HEIC 或其他格式，但被改名为 `.jpg`。
- 扩展名与内部格式不一致。

使用图片软件真正另存为 PNG/JPG，或者移出 `target` 后再运行。

### `FontSize must be <= 200`

V5 Fast 已使用下面的限制处理超高分辨率截图：

```matlab
fontSize = min(200, max(15, round(imageWidth / 25)));
```

如果仍看到该错误，请确认运行的是最新脚本，而不是旧副本。

### 默认字体不包含指定字符

如果 `insertText` 报告默认字体不包含某些字符，通常只影响输出图片上的标注文字，不影响分类结果。当前状态文字采用英文，以减少字体兼容问题。

### `Undefined function or variable 'resnet18'`

安装 `Deep Learning Toolbox Model for ResNet-18 Network` 支持包，然后重新启动 MATLAB。

## 出错后从中间继续

如果程序已经完成训练和头像阈值校准，只是在读取目标图片或写出图片时停止，并且 MATLAB 工作区仍然保留：

1. 不要关闭 MATLAB。
2. 不要执行 `clear` 或 `clear all`。
3. 修复对应文件或代码。
4. 在编辑器中找到需要重新开始的 `%%` 代码节。
5. 将光标放在该节内。
6. 点击 `Run Section`，或按 `Ctrl + Enter`。

例如，修复损坏目标图片后，可从下面一节重新运行：

```matlab
%% -------------------- 读取目标图片 --------------------
```

如果 MATLAB 已关闭或工作区被清空，则需要重新完整运行。

## 上传 GitHub 时的隐私建议

建议仓库中只上传：

```text
emilia_ticket_classifier_v5_fast.m
README.md
```

不建议上传训练样本、目标票根、参考头像和运行结果。即使仓库目前是私有的，也建议避免提交可能包含个人信息或版权素材的图片。

可以使用以下 `.gitignore`：

```gitignore
/sample/
/target/
/reference/
/unreadable/
/result*/
*.mat
*.asv
Thumbs.db
desktop.ini
```

## 免责声明

本项目用于图像分类实验和辅助统计。模型结果可能受到样本偏差、截图压缩、遮挡、水印、分辨率和参考图片质量影响。对于重要统计，应保留人工复核流程，并妥善保护票根中可能包含的个人信息。
