[UuidNotDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/uuids/UuidNotDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotDefaultFailNoMessage() {
		UUID valueA = UUID.randomUUID();
		try
		{
			if(checker.isUuidNotDefault(this, valueA))
			{
				failer.failUuidNotDefault(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectNotDefaultFailMessage() {
		UUID valueA = UUID.randomUUID();
		try
		{
			if(checker.isUuidNotDefault(this, valueA))
			{
				failer.failUuidNotDefault(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectNullFail() {
		UUID referenceA = null;
		try
		{
			if(checker.isUuidNotDefault(this, referenceA))
			{
				failer.failUuidNotDefault(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;
		}
	}

	
	@Test
	public void testObjectDefaultNoFail() {
		UUID valueA = new UUID(0, 0);
		if(checker.isUuidNotDefault(this, valueA))
		{
			failer.failUuidNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testObjectDefaultChangedNoFail() {
		UUID valueA = UUID.randomUUID();
		checker.setUuidDefault(valueA);
		if(checker.isUuidNotDefault(this, valueA))
		{
			failer.failUuidNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*UuidNotDefaultTest.testObjectNotDefaultFailNoMessage: UUID 'valueA'(fe69d5e6-2cd9-4dac-8c7a-bc7aec29e81a) is NOT default(00000000-0000-0000-0000-000000000000).*

*UuidNotDefaultTest.testObjectNotDefaultFailMessage: UUID 'valueA'(1e46b8de-763c-4802-85d5-8f1ad254fbfc) is NOT default(00000000-0000-0000-0000-000000000000). Extra info goes here.*

*UuidNotDefaultTest.testObjectNullFail: UUID 'referenceA'(null) is NOT default(00000000-0000-0000-0000-000000000000).*
