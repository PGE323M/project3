FROM mcr.microsoft.com/devcontainers/miniconda:0-3

# Keep the base image's Conda tooling separate from the numerical environment.
COPY environment.yml /tmp/project3-environment.yml
RUN conda env create --name project3 --file /tmp/project3-environment.yml \
    && /opt/conda/envs/project3/bin/python -m ipykernel install \
        --prefix=/opt/conda/envs/project3 --name project3 \
        --display-name "Python (project3)" \
    && conda config --system --set auto_activate_base false \
    && conda clean --all --yes \
    && rm /tmp/project3-environment.yml
# Login shells reset PATH; preserve all existing profiles and add only this path.
RUN printf '%s\n' 'export PATH="/opt/conda/envs/project3/bin:$PATH"' > /etc/profile.d/zz-project3-path.sh
ENV PATH="/opt/conda/envs/project3/bin:${PATH}"
