FROM python:3.9.13-buster

RUN apt update
RUN apt -y install ruby ruby-dev

RUN gem install public_suffix -v 4.0.7
RUN gem install gazer

RUN pip install looker-deployer
RUN pip install henry
