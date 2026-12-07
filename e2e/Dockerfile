# The official LiteLLM proxy image with corveil-litellm installed by pip, as
# the README tells users to do. Nothing is mounted next to config.yaml, so the
# proxy can only find the callback as an installed package.
#
#   LITELLM_IMAGE  the proxy image to build on (default: the stable tag)
#   INSTALL        what to pip install: the wheel run.sh built from this
#                  checkout (the default), or a release such as
#                  corveil-litellm==0.5.0 to check what PyPI serves
#
# The wheel is bind-mounted for the install step only, so it never lands in a
# layer and nothing has to be deleted afterwards. The image runs as a non-root
# user (USER 65532 since late 2026), which could not remove a COPYed wheel.

ARG LITELLM_IMAGE=ghcr.io/berriai/litellm:main-stable
FROM ${LITELLM_IMAGE}
ARG INSTALL="/tmp/dist/*.whl"
RUN --mount=type=bind,source=.work/dist,target=/tmp/dist \
    python3 -m ensurepip \
 && python3 -m pip install --no-cache-dir ${INSTALL}
