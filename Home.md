Welcome to the h212 wiki!
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>候选人投票系统</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: "PingFang SC", "Microsoft YaHei", sans-serif; }
    body { background-color: #f5f7fa; padding: 15px; }
    .container { max-width: 640px; margin: 0 auto; background: white; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); padding: 20px; }
    h1 { text-align: center; color: #333; margin-bottom: 15px; font-size: 18px; }
    .rules { background-color: #f0f8ff; padding: 10px; border-left: 3px solid #4285f4; margin-bottom: 15px; font-size: 13px; line-height: 1.5; }
    .candidate-list { list-style: none; }
    .candidate-item { padding: 12px 0; border-bottom: 1px solid #eee; display: flex; justify-content: space-between; align-items: center; }
    .candidate-name { font-size: 14px; font-weight: 500; width: 60%; }
    .vote-buttons { width: 40%; display: flex; justify-content: space-between; }
    .btn { padding: 6px 10px; border: 1px solid #ddd; border-radius: 4px; cursor: pointer; background: white; font-size: 12px; transition: all 0.2s; }
    .btn.active { background-color: #4285f4; color: white; border-color: #4285f4; }
    .btn:disabled { opacity: 0.5; cursor: not-allowed; }
    .submit-btn { display: block; width: 100%; padding: 10px; background-color: #34a853; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 14px; margin-top: 15px; transition: background-color 0.2s; }
    .submit-btn:disabled { background-color: #888; cursor: not-allowed; }
    .submit-btn:hover:not(:disabled) { background-color: #2c974b; }
    .qrcode-box { margin-top: 20px; text-align: center; padding: 15px; background-color: #f9f9f9; border-radius: 4px; }
    .qrcode-title { font-size: 13px; color: #666; margin-bottom: 10px; }
    .result-box { margin-top: 20px; padding: 15px; background-color: #f9f9f9; border-radius: 4px; display: none; }
    .result-title { font-weight: bold; margin-bottom: 10px; color: #333; font-size: 14px; }
    .result-list { list-style: none; }
    .result-item { margin-bottom: 8px; font-size: 13px; }
    .result-name { display: inline-block; width: 120px; }
    .result-data { display: inline-block; }
    .approve-count { color: #34a853; }
    .oppose-count { color: #ea4335; }
    .abstain-count { color: #fbbc05; }
  </style>
</head>
<body>
  <div class="container">
    <h1>候选人投票</h1>
    <div class="rules">
      <p>投票规则：10位候选人需分别投「赞成」「反对」「弃权」三选一，赞成票最多选5人，提交后不可修改。</p>
    </div>
    
    <ul class="candidate-list" id="candidateList"></ul>
    
    <button class="submit-btn" id="submitBtn" disabled>提交投票</button>
    
    <div class="qrcode-box" id="qrcodeBox">
      <div class="qrcode-title">扫码分享投票</div>
      <img id="qrcodeImg" src="" alt="投票二维码" style="width: 150px; height: 150px; margin: 0 auto;">
    </div>
    
    <div class="result-box" id="resultBox">
      <h3 class="result-title">您的投票结果</h3>
      <ul class="result-list" id="resultList"></ul>
    </div>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/qrcode-generator@1.4.4/qrcode.min.js"></script>
  <script>
    // 候选人数据（10人）
    const candidates = [
      { id: 'c001', name: '候选人1' },
      { id: 'c002', name: '候选人2' },
      { id: 'c003', name: '候选人3' },
      { id: 'c004', name: '候选人4' },
      { id: 'c005', name: '候选人5' },
      { id: 'c006', name: '候选人6' },
      { id: 'c007', name: '候选人7' },
      { id: 'c008', name: '候选人8' },
      { id: 'c009', name: '候选人9' },
      { id: 'c010', name: '候选人10' }
    ];

    // 投票状态数据
    const voteState = {
      approve: [], // 已选赞成ID数组
      oppose: [],  // 已选反对ID数组
      abstain: [], // 已选弃权ID数组
      voteData: {} // 每位候选人的投票选择
    };

    // DOM元素
    const candidateListEl = document.getElementById('candidateList');
    const submitBtnEl = document.getElementById('submitBtn');
    const resultBoxEl = document.getElementById('resultBox');
    const resultListEl = document.getElementById('resultList');
    const qrcodeImgEl = document.getElementById('qrcodeImg');

    // 初始化页面
    function initPage() {
      renderCandidates();
      updateSubmitButtonState();
      generateQrcode();
    }

    // 渲染候选人列表
    function renderCandidates() {
      candidateListEl.innerHTML = '';
      candidates.forEach(candidate => {
        const itemEl = document.createElement('li');
        itemEl.className = 'candidate-item';
        itemEl.innerHTML = `
          <div class="candidate-name">${candidate.name}</div>
          <div class="vote-buttons">
            <button class="btn" data-id="${candidate.id}" data-type="approve">赞成</button>
            <button class="btn" data-id="${candidate.id}" data-type="oppose">反对</button>
            <button class="btn" data-id="${candidate.id}" data-type="abstain">弃权</button>
          </div>
        `;
        candidateListEl.appendChild(itemEl);

        // 绑定投票按钮事件
        const buttons = itemEl.querySelectorAll('.btn');
        buttons.forEach(btn => {
          btn.addEventListener('click', handleVoteClick);
        });
      });
    }

    // 处理投票点击
    function handleVoteClick(e) {
      const { id, type } = e.currentTarget.dataset;
      const btn = e.currentTarget;
      
      // 清除该候选人之前的选择状态
      clearCandidateVote(id);
      
      // 根据类型处理选择
      if (type === 'approve') {
        // 检查赞成票是否超过5人
        if (voteState.approve.length >= 5) {
          alert('赞成票最多只能选5个人！');
          return;
        }
        voteState.approve.push(id);
      } else if (type === 'oppose') {
        voteState.oppose.push(id);
      } else {
        voteState.abstain.push(id);
      }
      
      // 记录该候选人的投票选择
      voteState.voteData[id] = type;
      
      // 添加选中状态
      btn.classList.add('active');
      
      // 更新提交按钮状态
      updateSubmitButtonState();
    }

    // 清除候选人的投票状态
    function clearCandidateVote(candidateId) {
      const buttons = document.querySelectorAll(`.btn[data-id="${candidateId}"]`);
      buttons.forEach(btn => {
        btn.classList.remove('active');
      });
      
      // 从各投票数组中移除该候选人
      voteState.approve = voteState.approve.filter(id => id !== candidateId);
      voteState.oppose = voteState.oppose.filter(id => id !== candidateId);
      voteState.abstain = voteState.abstain.filter(id => id !== candidateId);
      
      // 清除该候选人的投票记录
      delete voteState.voteData[candidateId];
    }

    // 更新提交按钮状态
    function updateSubmitButtonState() {
      // 检查是否所有候选人都已投票（三选一）
      const allVoted = candidates.every(candidate => voteState.voteData[candidate.id]);
      
      submitBtnEl.disabled = !allVoted;
      if (allVoted) {
        submitBtnEl.classList.remove('submit-btn:disabled');
      }
    }

    // 提交投票
    function submitVote() {
      // 验证所有候选人都已投票
      if (!candidates.every(candidate => voteState.voteData[candidate.id])) {
        alert('请为所有候选人完成投票！');
        return;
      }
      
      // 显示结果
      renderVoteResults();
      resultBoxEl.style.display = 'block';
      
      // 禁用所有投票按钮
      const buttons = document.querySelectorAll('.btn');
      buttons.forEach(btn => {
        btn.disabled = true;
      });
      submitBtnEl.disabled = true;
      submitBtnEl.innerHTML = '投票已提交';
      
      // 本地存储投票数据（模拟后端存储，实际需替换为API请求）
      saveVoteToLocalStorage();
    }

    // 渲染投票结果
    function renderVoteResults() {
      resultListEl.innerHTML = '';
      
      candidates.forEach(candidate => {
        const type = voteState.voteData[candidate.id];
        const itemEl = document.createElement('li');
        itemEl.className = 'result-item';
        
        let resultText = '';
        if (type === 'approve') {
          resultText = `<span class="result-name">${candidate.name}：</span><span class="result-data approve-count">赞成</span>`;
        } else if (type === 'oppose') {
          resultText = `<span class="result-name">${candidate.name}：</span><span class="result-data oppose-count">反对</span>`;
        } else {
          resultText = `<span class="result-name">${candidate.name}：</span><span class="result-data abstain-count">弃权</span>`;
        }
        
        itemEl.innerHTML = resultText;
        resultListEl.appendChild(itemEl);
      });
      
      // 统计总票数
      const totalResultEl = document.createElement('li');
      totalResultEl.className = 'result-item';
      totalResultEl.innerHTML = `
        <span class="result-name">总票数统计：</span>
        <span class="result-data approve-count">赞成 ${voteState.approve.length} 人</span>，
        <span class="result-data oppose-count">反对 ${voteState.oppose.length} 人</span>，
        <span class="result-data abstain-count">弃权 ${voteState.abstain.length} 人</span>
      `;
      resultListEl.appendChild(totalResultEl);
    }

    // 生成二维码（当前页面URL）
    function generateQrcode() {
      const url = window.location.href;
      const qr = qrcode(1, 'H');
      qr.addData(url);
      qr.make();
      qrcodeImgEl.src = 'data:image/png;base64,' + qr.createImgTag(4, 2);
    }

    // 本地存储投票数据（模拟后端，实际需对接API）
    function saveVoteToLocalStorage() {
      const userId = generateUserId(); // 生成唯一用户标识
      const voteData = {
        userId,
        voteState,
        timestamp: new Date().getTime()
      };
      try {
        const votes = JSON.parse(localStorage.getItem('votes')) || [];
        // 去重：同一用户仅保留最新投票
        const updatedVotes = votes.filter(v => v.userId !== userId);
        updatedVotes.push(voteData);
        localStorage.setItem('votes', JSON.stringify(updatedVotes));
      } catch (error) {
        console.error('本地存储失败', error);
      }
    }

    // 生成用户唯一标识（简单用时间戳+随机数）
    function generateUserId() {
      return `user_${Date.now()}_${Math.floor(Math.random() * 1000)}`;
    }

    // 页面加载完成后初始化
    window.addEventListener('load', initPage);
  </script>
</body>
</html>