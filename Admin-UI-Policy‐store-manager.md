
<h2 class="sr-only">Policy store management — upload, browse, and edit Cedarling .cjar archives</h2>
<style>
.ps-tbl{width:100%;border-collapse:collapse;font-size:13px;table-layout:fixed;}
.ps-tbl th{font-size:11px;color:var(--color-text-secondary);font-weight:500;padding:8px 10px;border-bottom:.5px solid var(--color-border-tertiary);text-align:left;white-space:nowrap;}
.ps-tbl td{padding:8px 10px;border-bottom:.5px solid var(--color-border-tertiary);vertical-align:middle;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;}
.ps-tbl tr:last-child td{border-bottom:none;}
.ps-tbl tbody tr:hover td{background:var(--color-background-secondary);}
.badge{display:inline-flex;align-items:center;gap:3px;font-size:11px;font-weight:500;padding:2px 8px;border-radius:10px;}
.b-active{background:var(--color-background-success);color:var(--color-text-success);}
.b-backup{background:var(--color-background-secondary);color:var(--color-text-secondary);border:.5px solid var(--color-border-secondary);}
.ic{background:none;border:.5px solid transparent;padding:3px 5px;cursor:pointer;color:var(--color-text-secondary);font-size:15px;border-radius:6px;display:inline-flex;align-items:center;margin:0 1px;}
.ic:hover{background:var(--color-background-secondary);border-color:var(--color-border-secondary);color:var(--color-text-primary);}
.ic.del:hover{background:var(--color-background-danger);color:var(--color-text-danger);border-color:var(--color-border-danger);}
.ic.ok:hover{background:var(--color-background-success);color:var(--color-text-success);border-color:var(--color-border-success);}
.tree-item{display:flex;align-items:center;gap:5px;padding:4px 7px;border-radius:6px;cursor:pointer;font-size:12px;color:var(--color-text-primary);user-select:none;}
.tree-item:hover{background:var(--color-background-secondary);}
.tree-item.sel{background:var(--color-background-info);color:var(--color-text-info);}
.met{background:var(--color-background-secondary);border-radius:8px;padding:10px 14px;}
.met .l{font-size:11px;color:var(--color-text-secondary);text-transform:uppercase;letter-spacing:.04em;margin:0 0 3px;}
.met .v{font-size:18px;font-weight:500;margin:0;}
.card{background:var(--color-background-primary);border:.5px solid var(--color-border-tertiary);border-radius:var(--border-radius-lg);overflow:hidden;}
.shead{display:flex;align-items:center;justify-content:space-between;padding:10px 14px;border-bottom:.5px solid var(--color-border-tertiary);}
.code{font-family:var(--font-mono);font-size:11.5px;background:var(--color-background-tertiary);color:var(--color-text-primary);border:none;padding:14px 16px;line-height:1.65;width:100%;box-sizing:border-box;resize:vertical;min-height:300px;outline:none;}
.ftb{display:flex;align-items:center;gap:6px;padding:8px 12px;border-bottom:.5px solid var(--color-border-tertiary);background:var(--color-background-secondary);}
.fpath{font-size:11px;color:var(--color-text-secondary);flex:1;font-family:var(--font-mono);}
.cstrip{padding:9px 14px;font-size:12px;display:flex;align-items:center;gap:8px;border-bottom:.5px solid var(--color-border-tertiary);}
.warn-strip{background:var(--color-background-warning);border-bottom-color:var(--color-border-warning);}
.danger-strip{background:var(--color-background-danger);border-bottom-color:var(--color-border-danger);}
</style>

<div id="v-list" style="padding-top:1rem;">
  <div style="display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:1.25rem;">
    <div>
      <h2 style="margin:0;font-size:18px;font-weight:500;">Policy store history</h2>
      <p style="margin:4px 0 0;font-size:13px;color:var(--color-text-secondary);">Cedarling .cjar archives · latest is active</p>
    </div>
    <button onclick="toggleUpload()" style="display:flex;align-items:center;gap:6px;font-size:13px;padding:7px 13px;">
      <i class="ti ti-upload" aria-hidden="true"></i> Upload new
    </button>
  </div>

  <div id="upload-panel" style="display:none;margin-bottom:1.25rem;">
    <div class="card" style="padding:16px;">
      <p style="font-size:13px;font-weight:500;margin:0 0 12px;">Upload policy store</p>
      <div style="border:1.5px dashed var(--color-border-secondary);border-radius:8px;padding:22px;text-align:center;background:var(--color-background-secondary);margin-bottom:12px;">
        <i class="ti ti-file-zip" style="font-size:28px;color:var(--color-text-secondary);margin-bottom:6px;display:block;" aria-hidden="true"></i>
        <p style="margin:0 0 8px;font-size:13px;color:var(--color-text-secondary);">Drop a .cjar file here</p>
        <button style="font-size:12px;padding:5px 12px;">Browse files</button>
      </div>
      <div style="margin-bottom:10px;">
        <label style="font-size:12px;color:var(--color-text-secondary);display:block;margin-bottom:4px;">Comments</label>
        <textarea id="up-comment" style="width:100%;box-sizing:border-box;font-size:13px;padding:8px;border:.5px solid var(--color-border-secondary);border-radius:6px;resize:vertical;height:54px;background:var(--color-background-primary);color:var(--color-text-primary);" placeholder="What changed in this policy store?"></textarea>
      </div>
      <div style="display:flex;gap:8px;justify-content:flex-end;">
        <button onclick="toggleUpload()" style="font-size:13px;padding:6px 12px;">Cancel</button>
        <button onclick="fakeUpload()" style="font-size:13px;padding:6px 12px;">Upload &amp; activate</button>
      </div>
    </div>
  </div>

  <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-bottom:1.25rem;">
    <div class="met"><p class="l">Total stores</p><p class="v" id="m-total">5</p></div>
    <div class="met"><p class="l">Active since</p><p class="v" style="font-size:13px;padding-top:2px;">Jun 29, 2026</p></div>
    <div class="met"><p class="l">Last backup</p><p class="v" style="font-size:13px;padding-top:2px;">Jun 21, 2026</p></div>
    <div class="met"><p class="l">Storage used</p><p class="v">248 KB</p></div>
  </div>

  <div class="card">
    <div class="shead">
      <span style="font-size:13px;font-weight:500;">All stores</span>
      <select style="font-size:12px;" id="status-filter" onchange="renderTable()">
        <option value="">All statuses</option>
        <option value="active">Active</option>
        <option value="backup">Backup</option>
      </select>
    </div>
    <div id="list-confirm" style="display:none;" class="cstrip danger-strip">
      <i class="ti ti-alert-triangle" style="color:var(--color-text-danger);font-size:15px;" aria-hidden="true"></i>
      <span id="list-confirm-msg" style="flex:1;color:var(--color-text-danger);"></span>
      <button onclick="confirmDo()" style="font-size:12px;padding:4px 10px;">Confirm</button>
      <button onclick="cancelConfirm()" style="font-size:12px;padding:4px 10px;">Cancel</button>
    </div>
    <table class="ps-tbl">
      <thead>
        <tr>
          <th style="width:34%;">Filename</th>
          <th style="width:9%;">Status</th>
          <th style="width:13%;">Uploaded</th>
          <th style="width:7%;">Size</th>
          <th style="width:14%;">By</th>
          <th style="width:15%;">Comments</th>
          <th style="width:8%;text-align:right;">Actions</th>
        </tr>
      </thead>
      <tbody id="tbl-body"></tbody>
    </table>
  </div>
</div>

<div id="v-explorer" style="padding-top:1rem;">
  <div style="display:flex;align-items:center;gap:10px;margin-bottom:1.25rem;">
    <button onclick="goBack()" style="display:flex;align-items:center;gap:4px;font-size:13px;padding:6px 10px;">
      <i class="ti ti-arrow-left" aria-hidden="true"></i> Back
    </button>
    <div style="flex:1;">
      <p id="exp-title" style="margin:0;font-size:14px;font-weight:500;font-family:var(--font-mono);"></p>
      <p id="exp-sub" style="margin:1px 0 0;font-size:12px;color:var(--color-text-secondary);"></p>
    </div>
    <button onclick="addFile()" style="display:flex;align-items:center;gap:5px;font-size:12px;padding:5px 10px;">
      <i class="ti ti-file-plus" aria-hidden="true"></i> Add file
    </button>
    <button onclick="downloadArchive()" style="display:flex;align-items:center;gap:5px;font-size:12px;padding:5px 10px;">
      <i class="ti ti-download" aria-hidden="true"></i> Download
    </button>
  </div>

  <div class="card">
    <div id="exp-confirm" style="display:none;" class="cstrip danger-strip">
      <i class="ti ti-alert-triangle" style="color:var(--color-text-danger);font-size:15px;" aria-hidden="true"></i>
      <span id="exp-confirm-msg" style="flex:1;color:var(--color-text-danger);"></span>
      <button onclick="confirmFileDelete()" style="font-size:12px;padding:4px 10px;">Delete</button>
      <button onclick="document.getElementById('exp-confirm').style.display='none'" style="font-size:12px;padding:4px 10px;">Cancel</button>
    </div>
    <div style="display:grid;grid-template-columns:210px 1fr;min-height:420px;">
      <div style="border-right:.5px solid var(--color-border-tertiary);padding:8px;overflow-y:auto;">
        <p style="font-size:10px;color:var(--color-text-secondary);margin:0 0 6px 3px;text-transform:uppercase;letter-spacing:.05em;font-weight:500;">Contents</p>
        <div id="tree-root"></div>
      </div>
      <div style="display:flex;flex-direction:column;">
        <div class="ftb">
          <i class="ti ti-file" style="font-size:14px;color:var(--color-text-secondary);" id="ftb-icon" aria-hidden="true"></i>
          <span id="file-path-label" class="fpath" style="color:var(--color-text-tertiary);">Select a file to view</span>
          <button id="btn-edit-save" onclick="toggleEdit()" style="display:none;font-size:12px;padding:4px 10px;">Edit</button>
          <button id="btn-discard" onclick="discardEdit()" style="display:none;font-size:12px;padding:4px 10px;">Discard</button>
          <button id="btn-del-file" onclick="askFileDelete()" class="ic del" style="display:none;" aria-label="Delete file" title="Delete file">
            <i class="ti ti-trash" aria-hidden="true"></i>
          </button>
        </div>
        <div style="flex:1;position:relative;">
          <div id="file-placeholder" style="height:300px;display:flex;align-items:center;justify-content:center;color:var(--color-text-tertiary);">
            <div style="text-align:center;">
              <i class="ti ti-files" style="font-size:30px;display:block;margin-bottom:6px;" aria-hidden="true"></i>
              <p style="font-size:13px;margin:0;">Select a file from the tree</p>
            </div>
          </div>
          <textarea id="code-editor" class="code" style="display:none;" spellcheck="false" readonly></textarea>
        </div>
        <div id="add-file-panel" style="display:none;padding:12px 14px;border-top:.5px solid var(--color-border-tertiary);background:var(--color-background-secondary);">
          <p style="font-size:12px;font-weight:500;margin:0 0 8px;">New file path</p>
          <div style="display:flex;gap:8px;align-items:flex-end;">
            <div style="flex:1;">
              <input id="new-file-path" type="text" style="width:100%;box-sizing:border-box;font-size:12px;font-family:var(--font-mono);" placeholder="policies/new-policy.cedar">
            </div>
            <button onclick="confirmAddFile()" style="font-size:12px;padding:6px 12px;white-space:nowrap;">Create</button>
            <button onclick="document.getElementById('add-file-panel').style.display='none'" style="font-size:12px;padding:6px 10px;">Cancel</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div id="unsaved-bar" style="display:none;margin-top:10px;padding:9px 14px;background:var(--color-background-warning);border:.5px solid var(--color-border-warning);border-radius:8px;display:none;align-items:center;gap:10px;">
    <i class="ti ti-pencil" style="color:var(--color-text-warning);font-size:15px;" aria-hidden="true"></i>
    <span style="font-size:13px;color:var(--color-text-warning);flex:1;">Unsaved changes — download the modified archive to persist.</span>
    <button onclick="downloadArchive()" style="font-size:12px;padding:4px 10px;">Download modified</button>
  </div>
</div>

<div id="toast" style="display:none;margin-top:10px;">
  <div style="background:var(--color-background-success);border:.5px solid var(--color-border-success);border-radius:8px;padding:9px 14px;display:flex;align-items:center;gap:8px;">
    <i class="ti ti-check" style="color:var(--color-text-success);font-size:15px;" aria-hidden="true"></i>
    <span id="toast-msg" style="font-size:13px;color:var(--color-text-success);"></span>
  </div>
</div>

<script>
const stores = [
  {id:1,filename:'policy-store-2026-06-29_14-32-01.cjar',status:'active',uploaded:'2026-06-29 14:32',size:'48 KB',by:'admin@gluu.org',comments:'Added auditor role with Clients access'},
  {id:2,filename:'policy-store-2026-06-21_09-15-44.cjar',status:'backup',uploaded:'2026-06-21 09:15',size:'45 KB',by:'admin@gluu.org',comments:'Removed SAML scope from viewer role'},
  {id:3,filename:'policy-store-2026-06-10_16-48-22.cjar',status:'backup',uploaded:'2026-06-10 16:48',size:'52 KB',by:'devops@gluu.org',comments:'Initial production policy store'},
  {id:4,filename:'policy-store-2026-05-28_11-02-33.cjar',status:'backup',uploaded:'2026-05-28 11:02',size:'51 KB',by:'devops@gluu.org',comments:'Testing viewer role restrictions'},
  {id:5,filename:'policy-store-2026-05-15_08-55-19.cjar',status:'backup',uploaded:'2026-05-15 08:55',size:'52 KB',by:'admin@gluu.org',comments:'Base store after Flex 6.2 upgrade'},
];

const fileTree={
  'META-INF/':{
    'MANIFEST.MF':`Manifest-Version: 1.0\nCreated-By: Agama-Lab 2.1.0\nPolicy-Store-Version: 1\nSchema-Version: 1\nStore-ID: gluu-flex-admin-ui-v1\n`
  },
  'policies/':{
    'admin.cedar':`@id("AdminFullAccess")\npermit (\n  principal,\n  action in [\n    GluuFlexAdminUI::Action::"read",\n    GluuFlexAdminUI::Action::"write",\n    GluuFlexAdminUI::Action::"delete"\n  ],\n  resource\n)\nwhen {\n  context has tokens.gluuflexadminui_userinfo_token &&\n  context.tokens.gluuflexadminui_userinfo_token\n    .hasTag("jansAdminUIRole") &&\n  context.tokens.gluuflexadminui_userinfo_token\n    .getTag("jansAdminUIRole").contains("admin")\n};\n`,
    'viewer.cedar':`@id("ViewerReadOnly")\npermit (\n  principal,\n  action in GluuFlexAdminUI::Action::"read",\n  resource\n)\nwhen {\n  context has tokens.gluuflexadminui_userinfo_token &&\n  context.tokens.gluuflexadminui_userinfo_token\n    .hasTag("jansAdminUIRole") &&\n  context.tokens.gluuflexadminui_userinfo_token\n    .getTag("jansAdminUIRole").contains("viewer")\n};\n`,
    'auditor.cedar':`@id("AuditorCanManageClients")\npermit (\n  principal,\n  action in [\n    GluuFlexAdminUI::Action::"read",\n    GluuFlexAdminUI::Action::"write",\n    GluuFlexAdminUI::Action::"delete"\n  ],\n  resource in GluuFlexAdminUIResources::Features::"Clients"\n)\nwhen {\n  context has tokens.gluuflexadminui_userinfo_token &&\n  context.tokens.gluuflexadminui_userinfo_token\n    .hasTag("jansAdminUIRole") &&\n  context.tokens.gluuflexadminui_userinfo_token\n    .getTag("jansAdminUIRole").contains("auditor")\n};\n`,
  },
  'schema/':{
    'schema.cedar':`namespace GluuFlexAdminUI {\n  action "read";\n  action "write";\n  action "delete";\n}\n\nnamespace GluuFlexAdminUIResources {\n  entity Features;\n  entity ParentResource {\n    features: Set<Features>\n  };\n}\n`,
  },
  'trusted_issuers.json':`{\n  "trusted_issuers": [\n    {\n      "name": "Gluu Auth Server",\n      "openid_configuration_endpoint":\n        "https://your-host/.well-known/openid-configuration",\n      "token_metadata_sources": [\n        "access_token",\n        "id_token",\n        "userinfo_token"\n      ]\n    }\n  ]\n}\n`,
  'policy-store.json':`{\n  "policy_store_id": "gluu-flex-admin-ui-v1",\n  "version": "1.0.0",\n  "description": "Gluu Flex Admin UI access control policies",\n  "created_at": "2026-06-29T14:32:01Z",\n  "schema_file": "schema/schema.cedar",\n  "policies_dir": "policies/",\n  "trusted_issuers_file": "trusted_issuers.json"\n}\n`,
};

const treeExpanded={'META-INF/':false,'policies/':true,'schema/':false};
let currentStore=null,selectedFilePath=null,editMode=false,modified={},pendingListConfirm=null;

function renderTable(){
  const filter=document.getElementById('status-filter').value;
  const rows=(filter?stores.filter(s=>s.status===filter):stores);
  document.getElementById('tbl-body').innerHTML=rows.map(s=>`
    <tr>
      <td style="font-family:var(--font-mono);font-size:11.5px;" title="${s.filename}">${s.filename}</td>
      <td><span class="badge ${s.status==='active'?'b-active':'b-backup'}">${s.status==='active'?'&#x2713; active':'backup'}</span></td>
      <td style="color:var(--color-text-secondary);font-size:12px;">${s.uploaded}</td>
      <td style="color:var(--color-text-secondary);font-size:12px;">${s.size}</td>
      <td style="font-size:12px;color:var(--color-text-secondary);" title="${s.by}">${s.by}</td>
      <td style="font-size:12px;color:var(--color-text-secondary);" title="${s.comments}">${s.comments}</td>
      <td style="text-align:right;white-space:nowrap;">
        <button class="ic" onclick="openExplorer(${s.id})" title="Open archive" aria-label="Open archive"><i class="ti ti-folder-open"></i></button>
        ${s.status!=='active'?`<button class="ic ok" onclick="askActivate(${s.id})" title="Set active" aria-label="Set active"><i class="ti ti-player-play"></i></button>`:''}
        <button class="ic" onclick="dlStore(${s.id})" title="Download" aria-label="Download"><i class="ti ti-download"></i></button>
        ${s.status!=='active'?`<button class="ic del" onclick="askDelete(${s.id})" title="Delete" aria-label="Delete"><i class="ti ti-trash"></i></button>`:''}
      </td>
    </tr>
  `).join('');
  document.getElementById('m-total').textContent=stores.length;
}

function toggleUpload(){
  const p=document.getElementById('upload-panel');
  p.style.display=p.style.display==='none'?'block':'none';
}
function fakeUpload(){
  const comment=document.getElementById('up-comment').value||'Policy store uploaded';
  const now=new Date();
  const pad=n=>String(n).padStart(2,'0');
  const ts=`${now.getFullYear()}-${pad(now.getMonth()+1)}-${pad(now.getDate())}_${pad(now.getHours())}-${pad(now.getMinutes())}-${pad(now.getSeconds())}`;
  stores.forEach(s=>s.status='backup');
  stores.unshift({id:Date.now(),filename:`policy-store-${ts}.cjar`,status:'active',uploaded:`${now.getFullYear()}-${pad(now.getMonth()+1)}-${pad(now.getDate())} ${pad(now.getHours())}:${pad(now.getMinutes())}`,size:'49 KB',by:'admin@gluu.org',comments:comment});
  toggleUpload();
  renderTable();
  showToast('Policy store uploaded and activated.');
}

function openExplorer(id){
  currentStore=stores.find(s=>s.id===id);
  selectedFilePath=null;editMode=false;modified={};
  document.getElementById('v-list').style.display='none';
  document.getElementById('v-explorer').style.display='block';
  document.getElementById('exp-title').textContent=currentStore.filename;
  document.getElementById('exp-sub').textContent=`Uploaded ${currentStore.uploaded} by ${currentStore.by} · ${currentStore.size} · ${currentStore.status}`;
  document.getElementById('file-path-label').textContent='Select a file to view';
  document.getElementById('file-placeholder').style.display='flex';
  document.getElementById('code-editor').style.display='none';
  document.getElementById('btn-edit-save').style.display='none';
  document.getElementById('btn-discard').style.display='none';
  document.getElementById('btn-del-file').style.display='none';
  document.getElementById('unsaved-bar').style.display='none';
  document.getElementById('exp-confirm').style.display='none';
  renderTree();
}
function goBack(){
  document.getElementById('v-explorer').style.display='none';
  document.getElementById('v-list').style.display='block';
  renderTable();
}

function getContent(path){
  if(modified[path]!==undefined)return modified[path];
  const parts=path.split('/');
  if(parts.length===1)return typeof fileTree[parts[0]]==='string'?fileTree[parts[0]]:'';
  const folder=parts[0]+'/';
  return(fileTree[folder]&&fileTree[folder][parts[1]])||'';
}

function fileIcon(name){
  if(name.endsWith('.cedar'))return 'ti-file-code';
  if(name.endsWith('.json'))return 'ti-file-text';
  if(name.endsWith('.MF'))return 'ti-file-description';
  return 'ti-file';
}

function renderTree(){
  let html='';
  for(const key of Object.keys(fileTree)){
    if(key.endsWith('/')){
      const exp=treeExpanded[key];
      html+=`<div class="tree-item" onclick="toggleFolder('${key}')">
        <i class="ti ${exp?'ti-folder-open':'ti-folder'}" style="font-size:13px;color:var(--color-text-secondary);" aria-hidden="true"></i>
        <span style="flex:1;">${key}</span>
        <i class="ti ${exp?'ti-chevron-down':'ti-chevron-right'}" style="font-size:10px;color:var(--color-text-tertiary);" aria-hidden="true"></i>
      </div>`;
      if(exp){
        Object.keys(fileTree[key]).forEach(f=>{
          if(modified[key+f]===null)return;
          const path=key+f,isSel=selectedFilePath===path;
          html+=`<div class="tree-item${isSel?' sel':''}" style="padding-left:20px;" onclick="selectFile('${path}')">
            <i class="ti ${fileIcon(f)}" style="font-size:12px;" aria-hidden="true"></i>
            <span style="flex:1;">${f}</span>
            ${modified[path]!==undefined?'<span style="font-size:9px;color:var(--color-text-warning);">●</span>':''}
          </div>`;
        });
      }
    } else {
      if(modified[key]===null)continue;
      const isSel=selectedFilePath===key;
      html+=`<div class="tree-item${isSel?' sel':''}" onclick="selectFile('${key}')">
        <i class="ti ${fileIcon(key)}" style="font-size:12px;" aria-hidden="true"></i>
        <span style="flex:1;">${key}</span>
        ${modified[key]!==undefined?'<span style="font-size:9px;color:var(--color-text-warning);">●</span>':''}
      </div>`;
    }
  }
  document.getElementById('tree-root').innerHTML=html;
}

function toggleFolder(key){treeExpanded[key]=!treeExpanded[key];renderTree();}

function selectFile(path){
  if(editMode&&selectedFilePath){
    modified[selectedFilePath]=document.getElementById('code-editor').value;
  }
  selectedFilePath=path;editMode=false;
  const ta=document.getElementById('code-editor');
  ta.value=getContent(path);
  ta.readOnly=true;
  ta.style.display='block';
  document.getElementById('file-placeholder').style.display='none';
  document.getElementById('file-path-label').textContent=path;
  document.getElementById('ftb-icon').className='ti '+fileIcon(path.split('/').pop());
  document.getElementById('btn-edit-save').style.display='inline-flex';
  document.getElementById('btn-edit-save').textContent='Edit';
  document.getElementById('btn-discard').style.display='none';
  document.getElementById('btn-del-file').style.display='inline-flex';
  renderTree();
}

function toggleEdit(){
  const ta=document.getElementById('code-editor'),btn=document.getElementById('btn-edit-save'),dis=document.getElementById('btn-discard');
  if(!editMode){
    editMode=true;ta.readOnly=false;ta.focus();btn.textContent='Save';dis.style.display='inline-flex';
  } else {
    modified[selectedFilePath]=ta.value;
    editMode=false;ta.readOnly=true;btn.textContent='Edit';dis.style.display='none';
    document.getElementById('unsaved-bar').style.display='flex';
    renderTree();showToast('Changes saved in memory. Download the archive to apply.');
  }
}
function discardEdit(){
  editMode=false;
  document.getElementById('code-editor').value=getContent(selectedFilePath);
  document.getElementById('code-editor').readOnly=true;
  document.getElementById('btn-edit-save').textContent='Edit';
  document.getElementById('btn-discard').style.display='none';
}
function askFileDelete(){
  if(!selectedFilePath)return;
  document.getElementById('exp-confirm-msg').textContent=`Delete "${selectedFilePath}" from this archive?`;
  document.getElementById('exp-confirm').style.display='flex';
}
function confirmFileDelete(){
  modified[selectedFilePath]=null;
  selectedFilePath=null;
  document.getElementById('file-placeholder').style.display='flex';
  document.getElementById('code-editor').style.display='none';
  document.getElementById('btn-edit-save').style.display='none';
  document.getElementById('btn-discard').style.display='none';
  document.getElementById('btn-del-file').style.display='none';
  document.getElementById('file-path-label').textContent='Select a file to view';
  document.getElementById('exp-confirm').style.display='none';
  document.getElementById('unsaved-bar').style.display='flex';
  renderTree();showToast('File removed. Download archive to apply.');
}
function addFile(){
  const p=document.getElementById('add-file-panel');
  p.style.display=p.style.display==='none'?'block':'none';
  if(p.style.display==='block')document.getElementById('new-file-path').focus();
}
function confirmAddFile(){
  const path=document.getElementById('new-file-path').value.trim();
  if(!path)return;
  const parts=path.split('/');
  if(parts.length>1){
    const folder=parts[0]+'/';
    if(!fileTree[folder]){fileTree[folder]={};treeExpanded[folder]=true;}
    fileTree[folder][parts[1]]='';
  } else {
    fileTree[path]='';
  }
  modified[path]='';
  document.getElementById('new-file-path').value='';
  document.getElementById('add-file-panel').style.display='none';
  renderTree();selectFile(path);toggleEdit();
  document.getElementById('unsaved-bar').style.display='flex';
}
function askActivate(id){
  const s=stores.find(x=>x.id===id);
  pendingListConfirm={type:'activate',id};
  document.getElementById('list-confirm-msg').textContent=`Set "${s.filename}" as active? Current active store becomes backup.`;
  document.getElementById('list-confirm').style.display='flex';
}
function askDelete(id){
  const s=stores.find(x=>x.id===id);
  pendingListConfirm={type:'delete',id};
  document.getElementById('list-confirm-msg').textContent=`Permanently delete "${s.filename}"?`;
  document.getElementById('list-confirm').style.display='flex';
}
function confirmDo(){
  if(!pendingListConfirm)return;
  if(pendingListConfirm.type==='activate'){
    stores.forEach(s=>s.status=s.id===pendingListConfirm.id?'active':'backup');
    showToast('Policy store activated.');
  } else {
    const idx=stores.findIndex(s=>s.id===pendingListConfirm.id);
    if(idx>-1)stores.splice(idx,1);
    showToast('Policy store deleted.');
  }
  cancelConfirm();renderTable();
}
function cancelConfirm(){
  pendingListConfirm=null;
  document.getElementById('list-confirm').style.display='none';
}
function dlStore(id){showToast('Download started.');}
function downloadArchive(){showToast('Downloading modified archive…');}
function showToast(msg){
  const t=document.getElementById('toast');
  document.getElementById('toast-msg').textContent=msg;
  t.style.display='block';
  setTimeout(()=>{t.style.display='none';},3200);
}

document.getElementById('v-explorer').style.display='none';
renderTable();
</script>
