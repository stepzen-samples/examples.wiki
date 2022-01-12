If you are external to StepZen, you must first create a [sample suggestion issue](https://github.com/stepzen-dev/stepzen-samples/blob/main/.github/ISSUE_TEMPLATE/sample-suggestion-template-.md) in the repository. You must then have it approved and assigned to you by a maintainer. 

Each StepZen sample must:

- [ ] feature StepZen in some prominent way
- [ ] include a short description of the project's tooling and architecture in the description box
- [ ] feature a README that has:

- an Introduction, a description of the project. 
Include what technologies it uses and why you picked them for the project. Include a screenshot of the homepage if it has one. 
- a Getting Started section that describes how to create a [StepZen account](https://stepzen.com/request-invite) and [how to install the StepZen CLI](https://stepzen.com/docs/quick-start), how to clone and run the project on your machine (git clone LINK_TO_REPO, yarn or npm command, .env, etc), how to get any API tokens or other necessary accounts.  
- a link to the [StepZen documentation](https://stepzen.com/docs) and [Discord]( https://discord.com/invite/9k2VdPn2FR) in case the user runs into any issues. 

- [ ] feature a `stepzen/` folder that is structured like so:

```
  .
    ├── index.graphql
    ├── config.yaml
    ├── ip-api
    │   └── ip-api.graphql
    └── frankfurter
         └── frankfurter.graphql
```

Note that the `index.graphql` and `config.yaml` files are on the top level, as well as the other folders (organized by service) that hold the schemas themselves. Double-check that `stepzen/config.yaml` is inside your `.gitignore`. 




