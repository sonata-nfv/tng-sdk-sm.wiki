# Clone

This repository uses submodules. Clone it recursively to get all required content.

	git clone --recurse-submodules https://github.com/sonata-nfv/tng-sdk-sm.git

# Installation

Set the GOPATH ENV parameter from the root of this repository

	export GOPATH=$(pwd)/go

Get the golang dependencies

	go get gopkg.in/yaml.v2
	go get github.com/nu7hatch/gouuid
	go get github.com/fatih/color

Build the project

	go build tng-sm

Install the project

	go install tng-sm

In order to test the specific managers natively, your python environment needs to be
configured. Execute

	./env_config.sh

The CLI tool needs to know where to find your version of this repository. Therefore,
on the root of this repository, set the following ENV parameter:

	export TNG_SM_PWD=$(pwd)