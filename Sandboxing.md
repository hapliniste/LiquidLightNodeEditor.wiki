# Node Execution Sandboxing

To prevent malicious code execution, every organization using the LiquidLight Node Editor system will have a node execution sandbox. This will allow the JavaScript code within the nodes to run in a restricted environment, limiting its access and capabilities and preventing it from interacting with other parts of the system. This will help prevent attackers from executing arbitrary code or accessing sensitive data.

## Enabling the Sandbox on a Node-by-Node Basis

The node execution sandbox can be enabled on a node-by-node basis, allowing organizations to choose which nodes should be sandboxed and which should be allowed to run without restriction. This could be useful if there are specific nodes that require more access or capabilities, but would also increase the complexity and overhead of managing the system.

## Performance Impact

If the performance of the system is not greatly impacted by enabling the sandbox, it could be a worthwhile trade-off to provide additional security and prevent malicious code execution. It would be important to monitor the performance of the system with and without the sandbox enabled to ensure that it remains performant and responsive to user needs.
