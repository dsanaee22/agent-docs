Is this logic triggered by a user intent (create, submit, cancel, approve)?
│
├── YES → Put it in an Action class
│         └── Is any sub-step reused elsewhere?
│               ├── YES → Extract that sub-step to its own Action
│               └── NO  → Keep it as a private method inside the Action
│
└── NO  → Is it a simple read / query / transform with no reuse?
          ├── YES → Put it directly in the Service method
          └── NO  → Still consider an Action if it's complex enough to test in isolation