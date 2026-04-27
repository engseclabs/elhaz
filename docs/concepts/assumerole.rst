.. _assumerole:

AssumeRole
==========

.. tip::

    The only required parameter for the ``AssumeRole`` object is ``RoleArn``.
    All other parameters are completely optional.

.. warning::

    Although you *may* provide ``TokenCode`` for MFA, **this is not recommended**.
    You will need to edit your config every time your MFA token changes, which is roughly every 30 seconds.
    Instead, provide a CLI command for your token provider to the ``command`` parameter in the :ref:`MFA <mfa>` object.
    :class:`boto3_refresh_session.methods.sts.STSRefreshableSession` will automatically call your token provider command and use the output from stdout as the MFA token when needed.

The ``AssumeRole`` object in a config represents parameters for :meth:`STS.Client.assume_role`.

``AssumeRole`` can accept the following parameters in your config file:

.. code-block:: yaml

    AssumeRole:
      RoleArn: str
      RoleSessionName: str
      ExternalId: str
      SerialNumber: str
      TokenCode: str
      SourceIdentity: str
      Policy: str
      PolicyArns:
        - str
      Tags:
        - Key: str
          Value: str
      TransitiveTagKeys:
        - str
      ProvidedContexts:
        - ProviderArn: str
          ContextAssertion: str

.. _assumerole-session-policies:

Session policies: ``Policy`` and ``PolicyArns``
-----------------------------------------------

``Policy`` and ``PolicyArns`` are both **session policies** — IAM policies you attach at the moment of role assumption to further restrict what the resulting session can do.

.. important::

    Session policies can only **restrict** permissions, never expand them.
    The effective permissions of the session are the intersection of the role's identity-based policies and the session policies you provide.
    You cannot use a session policy to grant access that the role itself does not already have.

Use ``Policy`` to supply an inline JSON policy document directly in your config:

.. code-block:: yaml

    AssumeRole:
      RoleArn: arn:aws:iam::123456789012:role/MyRole
      Policy: '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"s3:GetObject","Resource":"arn:aws:s3:::my-bucket/*"}]}'

For readability, YAML block scalars work equally well:

.. code-block:: yaml

    AssumeRole:
      RoleArn: arn:aws:iam::123456789012:role/MyRole
      Policy: |
        {
          "Version": "2012-10-17",
          "Statement": [
            {
              "Effect": "Allow",
              "Action": "s3:GetObject",
              "Resource": "arn:aws:s3:::my-bucket/*"
            }
          ]
        }

Use ``PolicyArns`` to reference one or more existing managed policies by ARN — both AWS managed and customer managed policies are supported:

.. code-block:: yaml

    AssumeRole:
      RoleArn: arn:aws:iam::123456789012:role/MyRole
      PolicyArns:
        - arn:aws:iam::aws:policy/ReadOnlyAccess
        - arn:aws:iam::123456789012:policy/MyCustomPolicy

You can use both ``Policy`` and ``PolicyArns`` together. In that case, the session's effective permissions are the intersection of the role's policies with *all* provided session policies:

.. code-block:: yaml

    AssumeRole:
      RoleArn: arn:aws:iam::123456789012:role/MyRole
      Policy: '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"s3:*","Resource":"*"}]}'
      PolicyArns:
        - arn:aws:iam::aws:policy/ReadOnlyAccess