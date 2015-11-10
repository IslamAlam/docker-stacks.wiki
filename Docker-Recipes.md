This page captures recipes for extending the base stacks included in this repo. 

## Add RISE

From @pdonorio in https://github.com/jupyter/docker-stacks/issues/43

> There is a great repo called [RISE](https://github.com/damianavila/RISE) which allow via extension to create live slideshows of your notebooks, with no conversion, adding javascript Reveal.js.

> I like it a lot, and find my self often adding this feature on top of your official images.

> As a quick example of how you could do it, taken from my [personal repo](https://github.com/pdonorio/dockerizing/blob/master/python/py3plus/Dockerfile):

```
# Add Live slideshows with RISE
RUN wget https://github.com/pdonorio/RISE/archive/master.tar.gz \
    && tar xvzf *.gz && cd master && python3 setup.py install
```