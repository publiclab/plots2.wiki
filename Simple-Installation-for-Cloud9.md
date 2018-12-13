This is a quick installation for use with the cloud environment https://c9.io - for more standard, full instructions, see [prerequisites](https://github.com/publiclab/plots2/wiki/Prerequisites) and [installation](https://github.com/publiclab/plots2/wiki/Installation) section.

There is a wikihow page for [step by step installation](https://www.wikihow.com/Register-for-Cloud9)

Cloud9 was acquired by AWS, so you will be redirected to [this page](https://aws.amazon.com/cloud9/?origin=c9io)

1. Cloud9 at one time, required an invite to avoid having to enter a credit card, there's a workaround -- email plots-dev@googlegroups.com to ask for a free invite to get an account!
2. On GitHub, fork this repository to your own GitHub account, creating a `yourname/plots2` project.
3. Name your project, then, on https://c9.io, enter `https://github.com/<your-github-username>/plots2.git` in the "Clone from Git or Mercurial URL" field, and press **Create Workspace** 
4. Enter your username when prompted, and let it set things up.
5. Follow cloud9 specific [set up](https://github.com/publiclab/plots2/blob/master/install_cloudnine.sh)
6. Run `rails s -b $IP -p $PORT` when it's done, or `rake test` to run your tests!