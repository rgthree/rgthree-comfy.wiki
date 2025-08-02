Every once in a while there's a question about giving nodes functionality that feels like it should work, but is actually quite infeasible. This is usually some variation of a FAQ of "Can Fast Muter input be boolean to toggle?".

And it certainly makes sense to a user in that other nodes have toggles, and can be "sent" a boolean, why can't something like the Fast/Group Muter? I'll try to explain why it's not possible if you're interested to read through.

## Workflow Phases

It's helpful to understand that there are two phases of a workflow:

1. **The Workflow Design Phase** \
    \
    The Workflow Design Phase is the phase of a workflow as it sits in your browser. The manipulation your doing like adding nodes, setting values, writing prompts, connecting inputs, muting nodes, bypassing groups, etc. is all part of the Workflow Design phase. This phase exists _purely in your browser_, as you prepare your workflow to be sent to the backend to be executed. Which takes us to...

2. **The Workflow Execution Phase** \
    \
    After you're happy with your workflow, and you hit the "Run" (or "Queue" etc.) button, the browser takes a snapshot of your workflow as it exists and sends it to the local ComfyUI backend to be executed. It's during this phase that each node is evaluated, and the actual values are passed from one nodes' outputs to the next nodes' inputs, where that node can be evaluated once all it's inputs have been.


## Phases are independent.

Even though it kind of feels like these two phases are connected during execution, they are not and are very much independent and isolated from each other. Even though it may feel like they're connected, you can't change the Design of your workflow while after its sent for execution. 

**Muting/bypassing/enabling, just as changing a sampler or prompt, are all part of the Design Phase.** If you've noticed the green outline moving along your workflow while its executing, you may have also tried and realized that you can't just change nodes that haven't been outlined yet. This is because the workflow was already sent to the backend as a snapshot when you hit that "Run" button, and that's the workflow that's being executed no matter how you may try to change the workflow as it currently sits in the browser. Heck, even if you delete all the nodes in front of you after clicking "Run" ComfyUI is still going to execute the entire workflow... it may not have a Preview/Save node in the UI to show you, but it's still executing, and still putting an output into the filesystem.


## More Info on Inputs, Outputs and Connections

As ComfyUI executes the nodes along a workflow it is at that time that the values are sent from nodes' outputs to the next nodes inputs. No data is sent between these connections during the Design Phase.

However, it should be noted that rgthree-comfy also uses connections on some nodes to simply show a relationship between nodes, even if no data or execution happens on the backend. While this makes a lot of sense during the design phase, it likely adds to the confusion as it feels like these connections could possibly "send" data during execution. They cannot.

For example, a Relay and Repeater node can be connected, and help you to mute one set of nodes when another node is muted. However, no data is passed between these nodes during exection--actually, these nodes aren't even sent to the backend to be executed. Their connection is strictly to show a relationship between the two during the Design Phase. In hindsight, it may have been better to show such relationship without connections.


## Back to answer "Can Fast Muter input be boolean to toggle?"

So with the information above, hopefully it's a little clearer why this is infeasible.

- Muting/bypassing/enabling are part of the Design Phase.
- Data sent from outputs and inputs are during the Execution Phase.
- The design of a workflow that's already been sent to the backend cannot be changed by manipulating the workflow in the client; which is why we can't change a prompt, or quickly mute a node after it's been sent to the backend, but before the UI shows it's been executed.


## Is there anything that can be done?

Another node suite has/had a node called "Control Bridge" which can feel like it's manipulating the workflow when that node is executed. Though it's not actually changing the workflow; it's completely stopping the execution and then making a change, then re-sends the entire workflow again hoping everything prior will be cached by the backend. It's a bit too hacky for rgthree-comfy since it means you can't use random or changing values (like seeds) since that would cause the cache to be invalidated. But, if you don’t need dynamic values, that hack solution is the closest solution right now.

With that said, rgthree-comfy may be getting a new node that better allows automated work to be done during the Design Phase. Think of it like the new Power Puter node, but for the Design Phase.