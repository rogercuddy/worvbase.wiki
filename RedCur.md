[Flask Example](#flask-example)  
[Web Interface Example](#web-interface-example)  
[Proxy Headers Example](#proxy-headers-example)  

````html````
<body class="easyui-layout">
    <!-- Center Layout (DataGrid) -->
    <div data-options="region:'center'">
        <table id="dg" class="easyui-datagrid" style="width:100%;height:100%"
               data-options="
                   url: 'data.json',
                   method: 'get',
                   columns: [[
                       {field:'id',title:'ID'},
                       {field:'name',title:'Name',editor:'text'},
                       {field:'price',title:'Price',editor:'numberbox'}
                   ]],
                   toolbar: [{
                       text: 'Add',
                       iconCls: 'icon-add',
                       handler: addRow  // Updated add handler
                   }],
                   onAfterEdit: logEdit,
                   onBeforeDelete: logDelete
               ">
        </table>
    </div>

    <!-- East Layout (Change Log) -->
    <div data-options="region:'east', split:true" title="Change Log" style="width:250px;padding:10px;">
        <div id="changeLog" style="overflow-y:auto;height:100%"></div>
    </div>
</body>

<script>
// Modified logChange function to handle additions
function logChange(type, row) {
    const timestamp = new Date().toLocaleTimeString();
    const rowData = JSON.stringify(row, null, 2);
    
    const entry = $('<div>')
        .addClass(`${type}-entry`)
        .html(`
            <strong>[${timestamp}] ${type.toUpperCase()}:</strong>
            <pre>${rowData}</pre>
            <hr>
        `);
    
    $('#changeLog').prepend(entry);
}

// New add row function with new row marker
function addRow() {
    $('#dg').datagrid('appendRow', { 
        __isNew__: true  // Flag to identify new rows
    });
    const index = $('#dg').datagrid('getRows').length - 1;
    $('#dg').datagrid('beginEdit', index);
}

// Modified edit handler to detect new rows
function logEdit(index, row) {
    if (row.__isNew__) {
        delete row.__isNew__;  // Remove temporary marker
        logChange('added', row);
    } else {
        logChange('edited', row);
    }
}

// Existing delete handler remains the same
function logDelete(index, row) {
    logChange('removed', row);
    return true;
}

$(document).ready(function() {
    // Initialize DataGrid with save/cancel buttons
    $('#dg').datagrid({
        toolbar: [{
            text: 'Save',
            iconCls: 'icon-save',
            handler: function() {
                $('#dg').datagrid('endEdit');
            }
        }, {
            text: 'Cancel',
            iconCls: 'icon-undo',
            handler: function() {
                $('#dg').datagrid('cancelEdit');
            }
        }]
    });
});
</script>

<style>
/* Added style for new entries */
.removed-entry { color: #ff4444; padding: 5px; }
.edited-entry  { color: #44aaff; padding: 5px; }
.added-entry   { color: #44aa44; padding: 5px; }
#changeLog pre { 
    background: #f5f5f5; 
    padding: 5px;
    margin: 5px 0;
}
</style>
```

```html
<body class="easyui-layout">
    <!-- Center Layout (DataGrid) -->
    <div data-options="region:'center'">
        <table id="dg" class="easyui-datagrid" style="width:100%;height:100%"
               data-options="
                   url: 'data.json',
                   method: 'get',
                   columns: [[
                       {field:'id',title:'ID'},
                       {field:'name',title:'Name',editor:'text'},
                       {field:'price',title:'Price',editor:'numberbox'}
                   ]],
                   toolbar: [{
                       text: 'Add',
                       iconCls: 'icon-add',
                       handler: function(){ /* Add row logic */ }
                   }],
                   onAfterEdit: logEdit,
                   onBeforeDelete: logDelete
               ">
        </table>
    </div>

    <!-- East Layout (Change Log) -->
    <div data-options="region:'east', split:true" title="Change Log" style="width:250px;padding:10px;">
        <div id="changeLog" style="overflow-y:auto;height:100%"></div>
    </div>
</body>

<script>
function logChange(type, row) {
    const timestamp = new Date().toLocaleTimeString();
    const rowData = JSON.stringify(row, null, 2);
    
    const entry = $('<div>')
        .addClass(type === 'removed' ? 'removed-entry' : 'edited-entry')
        .html(`
            <strong>[${timestamp}] ${type.toUpperCase()}:</strong>
            <pre>${rowData}</pre>
            <hr>
        `);
    
    $('#changeLog').prepend(entry);
}

function logEdit(index, row) {
    logChange('edited', row);
}

function logDelete(index, row) {
    logChange('removed', row);
    return true; // Proceed with deletion
}

$(document).ready(function() {
    // Initialize DataGrid editors
    $('#dg').datagrid({
        onDelete: function(index, row) {
            // If using delete button implementation
            logChange('removed', row);
        }
    });
});
</script>

<style>
.removed-entry { color: #ff4444; padding: 5px; }
.edited-entry { color: #44aaff; padding: 5px; }
#changeLog pre { 
    background: #f5f5f5; 
    padding: 5px;
    margin: 5px 0;
}
</style>
```

```html
{
    text: 'Delete',
    iconCls: 'icon-remove',
    handler: function() {
        const row = $('#dg').datagrid('getSelected');
        if (row) {
            $('#dg').datagrid('deleteRow', row.index);
        }
    }
}

{
    text: 'Edit',
    iconCls: 'icon-edit',
    handler: function() {
        const row = $('#dg').datagrid('getSelected');
        if (row) {
            $('#dg').datagrid('beginEdit', row.index);
        }
    }
},
{
    text: 'Save',
    iconCls: 'icon-save',
    handler: function() {
        $('#dg').datagrid('endEdit');
    }
}
```

```html
<!-- Redis Tab - Revised Structure -->
<div title="Redis" style="padding:0;">
    <!-- Control Bar with All Buttons -->
    <div class="control-bar" style="padding:10px;background:#f5f5f5;border-bottom:1px solid #ddd">
        <select id="env" class="easyui-combobox" style="width:100px;">
            <option value="dev">Dev</option>
            <option value="qa">QA</option>
            <option value="uat">UAT</option>
            <option value="rt">RT</option>
            <option value="prod">Prod</option>
        </select>

        <!-- Action Buttons Group -->
        <div style="display:inline-block;margin-left:15px;">
            <a class="easyui-linkbutton" iconCls="icon-reload" onclick="loadData()">Load</a>
            <a class="easyui-linkbutton" iconCls="icon-save" onclick="saveData()">Save</a>
            <a class="easyui-linkbutton" iconCls="icon-add" onclick="addRow()">Add Row</a>
            <a class="easyui-linkbutton" iconCls="icon-remove" onclick="removeRow()">Remove Row</a>
        </div>

        <!-- Status Lights - Right Side -->
        <div style="float:right;">
            <span style="margin-right:15px">Status:</span>
            <template v-for="env in ['dev','qa','uat','rt','prod']">
                <span style="margin-right:10px">{{env}}</span>
                <div :id="env+'-status'" class="status-light"></div>
            </template>
        </div>
    </div>

    <!-- Non-scrolling Pane with Fixed Header DataGrid -->
    <div style="height:calc(100% - 42px);padding:0;overflow:hidden">
        <table id="dg" class="easyui-datagrid"
            style="width:100%;height:100%"
            data-options="
                rownumbers: true,
                singleSelect: true,
                fitColumns: true,
                scrollbarSize: 8,
                headerHeight: 30,
                rowHeight: 25,
                pagination: false,
                columns:[[
                    {field:'key',title:'Key',width:200,halign:'center'},
                    {field:'value',title:'Value',width:200,halign:'center'}
                ]]
            ">
        </table>
    </div>
</div>

<!-- CSS Additions -->
<style>
    /* Fixed header styling */
    .datagrid-header {
        position: sticky !important;
        top: 0;
        z-index: 2;
        background: white;
    }
    
    /* Scrollable body */
    .datagrid-body {
        overflow-y: auto !important;
        height: calc(100% - 30px) !important;
    }

    /* Status light colors */
    .status-light.online { background: #52c41a; }
    .status-light.offline { background: #ff4d4f; }
</style>
```

```python
@app.after_request
def add_headers(response):
    response.headers["Cache-Control"] = "no-store, no-cache, must-revalidate, max-age=0"
    response.headers["Pragma"] = "no-cache"
    response.headers["Expires"] = "0"
    # Optionally: ETag can be removed or randomized if needed.
    if "ETag" in response.headers:
        del response.headers["ETag"]
    return response

# less aggressive
@app.after_request
def add_headers(response: Response) -> Response:
    response.headers["Cache-Control"] = "no-store, no-cache, must-revalidate, max-age=0"
    response.headers["Pragma"] = "no-cache"
    response.headers["Expires"] = "0"
    return response
```

## Scroll2
```html
<!-- Redis Tab Pane -->
<div title="Redis" style="padding:0;overflow: hidden;">  <!-- Prevent pane scrolling -->
    <div class="control-bar">
        <!-- Environment Dropdown -->
        <select id="env" class="easyui-combobox" style="width:100px;">
            <option value="dev">Dev</option>
            <option value="qa">QA</option>
            <option value="uat">UAT</option>
            <option value="rt">RT</option>
            <option value="prod">Prod</option>
        </select>
        
        <!-- Load/Save Buttons -->
        <a class="easyui-linkbutton" iconCls="icon-reload" onclick="loadData()">Load</a>
        <a class="easyui-linkbutton" iconCls="icon-save" onclick="saveData()">Save</a>

        <!-- Status Indicators -->
        <div style="float:right;">
            <span v-for="env in ['dev','qa','uat','rt','prod']">
                {{env}} <div :id="env+'-status'" class="status-light"></div>
            </span>
        </div>
    </div>

    <!-- Scrollable DataGrid Container -->
    <div style="height: calc(100% - 42px);overflow-y: auto;">  <!-- Scrollable container -->
        <table id="dg" class="easyui-datagrid" 
            style="width:100%;height:auto;"  <!-- Height set to auto -->
            data-options="
                toolbar: '#tb',  <!-- Attach toolbar -->
                rownumbers: true,
                singleSelect: true,
                pagination: false,
                fitColumns: true,
                nowrap: false,  <!-- Allow text wrapping -->
                scrollOnSelect: false  <!-- Prevent scroll jump on row selection -->
            ">
            <thead>
                <tr>
                    <th data-options="field:'key',width:200,editor:'text'">Key</th>
                    <th data-options="field:'value',width:200,editor:'text'">Value</th>
                </tr>
            </thead>
        </table>
    </div>
    
    <!-- DataGrid Toolbar -->
    <div id="tb">
        <a class="easyui-linkbutton" iconCls="icon-add" plain="true" onclick="addRow()">Add Row</a>
        <a class="easyui-linkbutton" iconCls="icon-remove" plain="true" onclick="removeRow()">Remove Row</a>
    </div>
</div>

<!-- Add this CSS for scrollable datagrid -->
<style>
    .datagrid-body {
        overflow-y: auto !important;  /* Make datagrid body scrollable */
    }
    .datagrid-view {
        overflow: visible !important;  /* Ensure headers stay fixed */
    }
</style>

```

## Scroll the grid
```html
<!-- In your Redis tab section -->
<div title="Redis" style="padding:0;overflow: hidden;">  <!-- Add overflow:hidden to parent -->
    <div class="control-bar">
        <!-- ... existing control bar code ... -->
    </div>

    <!-- Modify datagrid container -->
    <div style="height: calc(100% - 42px);overflow-y: auto;">  <!-- Add scroll container -->
        <table id="dg" class="easyui-datagrid" 
            style="width:100%;height:auto;"  <!-- Change height to auto -->
            data-options="
                toolbar: '#tb',
                rownumbers: true,
                singleSelect: true,
                pagination: false,
                fitColumns: true,
                nowrap: false,  <!-- Add this for column text wrapping -->
                scrollOnSelect: false  <!-- Prevent scroll jump on row selection -->
            ">
            <!-- ... existing datagrid code ... -->
        </table>
    </div>
    
    <!-- ... existing toolbar code ... -->
</div>

<!-- Add this CSS -->
<style>
    .datagrid-body {
        overflow-y: auto !important;
    }
    .datagrid-view {
        overflow: visible !important;
    }
</style>
```

## Flask Example
```python
"""Flask application for managing configuration data using fakeredis.

This application simulates configuration data stored as Redis hashes (one per environment)
and provides endpoints for loading/saving configuration data as well as a status endpoint.
"""

from flask import Flask, render_template, request, jsonify
import random
from typing import Any, Dict
import logging
import fakeredis

app = Flask(__name__)
logging.basicConfig(level=logging.DEBUG, format="%(asctime)s - %(levelname)s - %(message)s")
logger = logging.getLogger(__name__)
# Create a global fakeredis instance to simulate Redis.
redis_client = fakeredis.FakeStrictRedis()

# Define the available environments.
ENVIRONMENTS = ['dev', 'qa', 'rt', 'uat', 'prod']


def initialize_data() -> None:
    """Initialize configuration data for each environment with at least 100 rows."""
    for env in ENVIRONMENTS:
        redis_key = f"{env}-config"
        # Generate 100 key/value pairs.
        data: Dict[str, str] = {f"Key{i}": f"{env.capitalize()} Value {i}" for i in range(1, 101)}
        redis_client.hmset(redis_key, data)


# Preload the data into the fakeredis instance.
initialize_data()


@app.route("/")
def index() -> str:
    """Render the main UI page with user information from the remote-user header."""
    username: str = request.headers.get("remote-user", "User Name goes here")
    return render_template("index.html", environments=ENVIRONMENTS, user=username)


@app.route("/load_config", methods=["GET"])
def load_config() -> Any:
    """Load configuration for a given environment.

    Expects query parameters:
      - env: one of dev, qa, rt, uat, prod.
      - encrypted: a flag that indicates the encryption state (ignored for now).

    Returns:
      A JSON object with the configuration data as a list of {"key": ..., "value": ...}.
    """
    env = request.args.get("env")
    encrypted = request.args.get("encrypted", "false")
    # logger.debug(f"Encrypted value is: {encrypted}")
    if env not in ENVIRONMENTS:
        return jsonify({"error": "Invalid environment"}), 400

    redis_key = f"{env}-config"
    config = redis_client.hgetall(redis_key)
    data = []
    for k, v in config.items():
        key_str = k.decode("utf-8") if isinstance(k, bytes) else k
        value_str = v.decode("utf-8") if isinstance(v, bytes) else v
        data.append({"key": key_str, "value": value_str})

    # Sort data by key for consistent ordering.
    data.sort(key=lambda x: x["key"])
    return jsonify({"data": data})


@app.route("/save_config", methods=["POST"])
def save_config() -> Any:
    """Save configuration data for a given environment.

    Expects a JSON payload with:
      - env: one of dev, qa, rt, uat, prod.
      - encrypted: encryption flag (ignored for now).
      - data: list of key/value pairs.
    """
    content = request.get_json()
    env = content.get("env")
    encrypted = content.get("encrypted", "false")
    data = content.get("data", [])

    if env not in ENVIRONMENTS:
        return jsonify({"error": "Invalid environment"}), 400

    redis_key = f"{env}-config"
    new_data = {item["key"]: item["value"] for item in data}

    # Overwrite the existing hash.
    redis_client.delete(redis_key)
    redis_client.hmset(redis_key, new_data)
    return jsonify({"status": "success"})


@app.route("/redis_status", methods=["GET"])
def redis_status() -> Any:
    """Return random status for each redis instance.

    For each environment, there is a 70% chance the instance is online and 30% chance offline.
    """
    statuses = {}
    for env in ENVIRONMENTS:
        statuses[env] = "online" if random.random() < 0.7 else "offline"
    return jsonify(statuses)


@app.route("/push", methods=["POST"])
def push() -> Any:
    """Simulate a push operation with a 50% chance of success or failure,
    optionally returning additional text.
    """
    is_success = random.choice([True, False])
    # 50% chance to include additional text.
    additional = " - Additional info provided." if random.choice([True, False]) else ""
    if is_success:
        return jsonify({"status": "success", "message": "Push operation succeeded" + additional})
    return jsonify({"status": "failure", "message": "Push operation failed" + additional})


if __name__ == "__main__":
    app.run(debug=True)

```

## Web Interface Example
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Configuration Manager</title>
    <!-- Include jQuery and jQuery EasyUI styles and scripts -->
    <link
      rel="stylesheet"
      type="text/css"
      href="https://www.jeasyui.com/easyui/themes/default/easyui.css"
    />
    <link
      rel="stylesheet"
      type="text/css"
      href="https://www.jeasyui.com/easyui/themes/icon.css"
    />
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
    <script src="https://www.jeasyui.com/easyui/jquery.easyui.min.js"></script>
    <style>
      /* Highlight edited rows with a slightly darker shade */
      .edited-row {
        background-color: #fff2b2;
      }
      /* Status indicator styles */
      .status-indicator {
        display: inline-block;
        width: 10px;
        height: 10px;
        border-radius: 50%;
        margin-left: 5px;
      }
      .online {
        background-color: green;
      }
      .offline {
        background-color: red;
      }
      /* Override datagrid cell style to use 10pt Arial */
      .datagrid-cell {
        font-size: 10pt;
        font-family: Arial, sans-serif;
      }
      /* Ensure the layout fills the viewport */
      html,
      body {
        height: 100%;
        margin: 0;
        padding: 0;
      }
    </style>
  </head>
  <body>
    <!-- EasyUI layout with north, west, south, and center panes -->
    <div class="easyui-layout" data-options="fit:true">
      <!-- North pane: header with user name and Redis status indicators -->
      <div data-options="region:'north'" style="height:60px; padding:10px;">
        <div style="float:left;">
          <!-- Display user name from template variable -->
          <span id="user-label">{{ user|default('User Name goes here') }}</span>
          <h2 style="display:inline; margin-left:20px;">Configuration Manager</h2>
        </div>
        <div style="float:right;">
          <span>Redis Status:</span>
          <span id="status-dev">
            Dev
            <span class="status-indicator" id="indicator-dev"></span>
          </span>
          <span id="status-qa">
            QA
            <span class="status-indicator" id="indicator-qa"></span>
          </span>
          <span id="status-rt">
            RT
            <span class="status-indicator" id="indicator-rt"></span>
          </span>
          <span id="status-uat">
            UAT
            <span class="status-indicator" id="indicator-uat"></span>
          </span>
          <span id="status-prod">
            Prod
            <span class="status-indicator" id="indicator-prod"></span>
          </span>
        </div>
      </div>

      <!-- West pane: placeholder for navigation -->
      <div data-options="region:'west'" style="width:200px; padding:10px;">
        <h3>Navigation</h3>
        <!-- Additional navigation items can be added here -->
      </div>

      <!-- South pane: footer -->
      <div data-options="region:'south'" style="height:40px; padding:10px;">
        <span>Footer information here</span>
      </div>

      <!-- Center pane: tabbed interface -->
      <div data-options="region:'center'" style="padding:10px;">
        <div class="easyui-tabs" style="width:100%; height:100%;">
          <!-- Redis tab -->
          <div title="Redis" style="padding:10px; height:100%;">
            <!-- Controls above grid -->
            <div style="margin-bottom:10px;">
              <label for="env-select">Environment:</label>
              <select id="env-select">
                {% for env in environments %}
                <option value="{{ env }}">{{ env.capitalize() }}</option>
                {% endfor %}
              </select>
              &nbsp;&nbsp;
              <label for="decryptSwitch">Decryption:</label>
              <input
                id="decryptSwitch"
                type="checkbox"
                class="easyui-switchbutton"
                data-options="onText:'On',offText:'OFF'"
              />
              &nbsp;&nbsp;
              <button id="load-btn">Load</button>
              <button id="save-btn">Save</button>
              <button id="push-btn">Push</button>
              <button id="discard-btn">Discard Changes</button>
            </div>
            <!-- Datagrid for configuration data with an attached toolbar -->
            <table
              id="config-grid"
              class="easyui-datagrid"
              title="Configuration Data"
              style="width:100%; height:calc(100% - 50px);"
              data-options="singleSelect:true, fitColumns:true, toolbar:'#grid-toolbar', onClickRow:onClickRow, onAfterEdit:onAfterEdit"
            >
              <thead>
                <tr>
                  <th data-options="field:'key',width:100,editor:'text'">Key</th>
                  <th data-options="field:'value',width:200,editor:'text'">Value</th>
                </tr>
              </thead>
            </table>
            <!-- Toolbar for the datagrid: Add Row and Remove Row -->
            <div id="grid-toolbar" style="padding:5px;">
              <button id="add-row-btn">Add Row</button>
              <button id="remove-row-btn">Remove Row</button>
            </div>
          </div>
          <!-- Utilities tab: content included from a separate file -->
          <div title="Utilities" style="padding:10px;">
            {% include 'utilities.html' %}
          </div>
        </div>
      </div>
    </div>

    <script>
      // Global variables to track current editing and unsaved changes.
      var currentEditIndex = undefined;
      var isDirty = false;
      var originalData = [];

      /**
       * Begin editing a row in the datagrid.
       * @param {number} index - Row index to edit.
       */
      function beginEditing(index) {
        $("#config-grid").datagrid("beginEdit", index);
        currentEditIndex = index;
      }

      /**
       * End editing of the current row.
       * @returns {boolean} True if editing ended successfully.
       */
      function endEditing() {
        if (currentEditIndex === undefined) return true;
        if ($("#config-grid").datagrid("validateRow", currentEditIndex)) {
          $("#config-grid").datagrid("endEdit", currentEditIndex);
          currentEditIndex = undefined;
          return true;
        }
        return false;
      }

      /**
       * Event handler: after a row has been edited.
       * @param {number} index - The row index.
       * @param {Object} row - The row data.
       * @param {Object} changes - The changes made.
       */
      function onAfterEdit(index, row, changes) {
        if (Object.keys(changes).length > 0) {
          // Highlight the row to indicate it has been modified.
          var rowIndex = $("#config-grid").datagrid("getRowIndex", row);
          var tr = $("#config-grid")
            .datagrid("getPanel")
            .find('tr[datagrid-row-index="' + rowIndex + '"]');
          tr.addClass("edited-row");
          isDirty = true;
        }
      }

      /**
       * Event handler: when a row is clicked.
       * @param {number} index - Row index clicked.
       * @param {Object} row - The row data.
       */
      function onClickRow(index, row) {
        if (currentEditIndex !== index) {
          if (endEditing()) {
            $("#config-grid").datagrid("selectRow", index);
            beginEditing(index);
          } else {
            $("#config-grid").datagrid("selectRow", currentEditIndex);
          }
        }
      }

      /**
       * Retrieve the encryption flag from the switchbutton.
       * @returns {string} "decrypt" if the switch is on, otherwise "keep".
       */
      function getEncryptionFlag() {
        return $("#decryptSwitch").is(":checked") ? "decrypt" : "keep";
      }

      /**
       * Load configuration data from the server for the selected environment.
       */
      function loadData() {
        var env = $("#env-select").val();
        var encryption = getEncryptionFlag();
        $.ajax({
          url: "/load_config",
          method: "GET",
          data: { env: env, encrypted: encryption },
          success: function (response) {
            originalData = response.data;
            $("#config-grid").datagrid("loadData", response.data);
            isDirty = false;
          },
          error: function () {
            $.messager.alert("Error", "Failed to load data.");
          },
        });
      }

      /**
       * Save the current grid data to the server.
       */
      function saveData() {
        var env = $("#env-select").val();
        var encryption = getEncryptionFlag();
        // End any editing.
        endEditing();
        var data = $("#config-grid").datagrid("getData").rows;
        $.ajax({
          url: "/save_config",
          method: "POST",
          contentType: "application/json",
          data: JSON.stringify({ env: env, encrypted: encryption, data: data }),
          success: function (response) {
            if (response.status === "success") {
              $.messager.alert("Success", "Data saved successfully.");
              // Reload data to clear edit highlights.
              loadData();
            } else {
              $.messager.alert("Error", "Failed to save data.");
            }
          },
          error: function () {
            $.messager.alert("Error", "Failed to save data.");
          },
        });
      }

      /**
       * Discard unsaved changes by reloading the original data.
       */
      function discardChanges() {
        if (isDirty) {
          $.messager.confirm("Confirm", "Discard unsaved changes?", function (r) {
            if (r) {
              loadData();
            }
          });
        } else {
          loadData();
        }
      }

      /**
       * Push the current configuration to the server after confirmation.
       */
      function pushData() {
        $.messager.confirm(
          "Confirm Push",
          "This will overwrite the existing configuration information in all redis instances. Are you certain you want to push?",
          function (r) {
            if (r) {
              var env = $("#env-select").val();
              var encryption = getEncryptionFlag();
              // End any editing.
              endEditing();
              var data = $("#config-grid").datagrid("getData").rows;
              $.ajax({
                url: "/push",
                method: "POST",
                contentType: "application/json",
                data: JSON.stringify({ env: env, encrypted: encryption, data: data }),
                success: function (response) {
                  var msg = "Status: " + response.status + "\nMessage: " + response.message;
                  $.messager.alert("Push Result", msg);
                },
                error: function () {
                  $.messager.alert("Error", "Failed to perform push operation.");
                },
              });
            }
          }
        );
      }

      $(function () {
        // Initialize datagrid event bindings.
        $("#config-grid").datagrid({
          onClickRow: onClickRow,
          onAfterEdit: onAfterEdit,
        });

        // When the environment selection changes, warn about unsaved changes.
        $("#env-select").change(function () {
          if (isDirty) {
            $.messager.confirm(
              "Confirm",
              "You have unsaved changes. Do you want to discard them and load new data?",
              function (r) {
                if (r) {
                  loadData();
                }
              }
            );
          } else {
            loadData();
          }
        });

        // Bind toolbar button actions.
        $("#load-btn").click(function () {
          if (isDirty) {
            $.messager.confirm(
              "Confirm",
              "You have unsaved changes. Discard them and reload data?",
              function (r) {
                if (r) {
                  loadData();
                }
              }
            );
          } else {
            loadData();
          }
        });

        $("#save-btn").click(function () {
          saveData();
        });

        $("#push-btn").click(function () {
          pushData();
        });

        $("#discard-btn").click(function () {
          discardChanges();
        });

        // Bind actions for grid toolbar buttons.
        $("#add-row-btn").click(function () {
          endEditing();
          $("#config-grid").datagrid("appendRow", { key: "", value: "" });
          var rows = $("#config-grid").datagrid("getRows");
          var newIndex = rows.length - 1;
          $("#config-grid").datagrid("selectRow", newIndex);
          beginEditing(newIndex);
          isDirty = true;
        });

        $("#remove-row-btn").click(function () {
          var row = $("#config-grid").datagrid("getSelected");
          if (row) {
            var index = $("#config-grid").datagrid("getRowIndex", row);
            $("#config-grid").datagrid("deleteRow", index);
            isDirty = true;
          } else {
            $.messager.alert("Warning", "Please select a row to remove.");
          }
        });

        // Bind change event for the decryption switch button.
        $("#decryptSwitch").change(function () {
          if (isDirty) {
            $.messager.confirm(
              "Confirm",
              "Changing encryption will reload data and discard unsaved changes. Continue?",
              function (r) {
                if (r) {
                  loadData();
                }
              }
            );
          } else {
            loadData();
          }
        });

        // Function to refresh the Redis status indicators.
        function refreshStatus() {
          $.ajax({
            url: "/redis_status",
            method: "GET",
            success: function (statuses) {
              for (var env in statuses) {
                var indicator = $("#indicator-" + env);
                if (statuses[env] === "online") {
                  indicator.removeClass("offline").addClass("online");
                } else {
                  indicator.removeClass("online").addClass("offline");
                }
              }
            },
            error: function () {
              console.error("Failed to fetch redis status.");
            },
          });
        }

        // Refresh status immediately and then every 90 seconds.
        refreshStatus();
        setInterval(refreshStatus, 90000);

        // Load data for the default selected environment.
        loadData();
      });
    </script>
  </body>
</html>

```

## Proxy Headers Example
```python
from flask import Flask, request, url_for
from werkzeug.middleware.proxy_fix import ProxyFix

class ReverseProxyConfig:
    def __init__(self, app):
        self.app = app
        self.configure_proxy_headers()
    
    def configure_proxy_headers(self):
        # Comprehensive proxy header handling
        self.app.wsgi_app = ProxyFix(
            self.app.wsgi_app, 
            x_for=1,    # X-Forwarded-For
            x_proto=1,  # X-Forwarded-Proto
            x_host=1,   # X-Forwarded-Host
            x_port=1,   # X-Forwarded-Port
            x_prefix=1  # X-Forwarded-Prefix
        )
        
        # Additional configuration
        self.app.config.update(
            SERVER_NAME=None,  # Allows more flexible routing
            APPLICATION_ROOT='/',  # Base application path
            PREFERRED_URL_SCHEME='http'  # Default scheme
        )

    def get_base_url(self):
        """
        Flexible base URL determination
        """
        # Priority order for determining base URL
        proxied_prefix = request.headers.get('X-Forwarded-Prefix', '')
        proxied_host = request.headers.get('X-Forwarded-Host', request.host)
        proxied_proto = request.headers.get('X-Forwarded-Proto', 'http')
        
        return f"{proxied_proto}://{proxied_host}{proxied_prefix}"

def create_app():
    app = Flask(__name__)
    ReverseProxyConfig(app)
    
    @app.route('/login')
    def login():
        # Uses dynamically generated URL
        base_url = ReverseProxyConfig(app).get_base_url()
        return f"Login Page. Base URL: {base_url}"
    
    return app

app = create_app()
```
```javascript
// Frontend JavaScript approach
function getBaseURL() {
    // Dynamically get base URL
    const baseURL = window.location.origin + 
                    (window.location.pathname.split('/')[1] ? 
                     '/' + window.location.pathname.split('/')[1] : 
                     '');
    return baseURL;
}

// Usage in AJAX calls
fetch(`${getBaseURL()}/api/endpoint`)
```

```text
# Apache httpd conf
<VirtualHost *:80>
    ProxyPass /sec http://127.0.0.1:5000/
    ProxyPassReverse /sec http://127.0.0.1:5000/
    
    # Important headers
    RequestHeader set X-Forwarded-Prefix "/sec"
    RequestHeader set X-Script-Name "/sec"
</VirtualHost>
```