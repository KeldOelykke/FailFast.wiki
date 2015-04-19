[LongNotDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/longs/LongNotDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotDefaultFailNoMessage() {
		long valueA = 1;
		try
		{
			if(checker.isLongNotDefault(this, valueA))
			{
				failer.failLongNotDefault(this, "valueA");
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
		long valueA = 1;
		try
		{
			if(checker.isLongNotDefault(this, valueA))
			{
				failer.failLongNotDefault(this, "valueA", "Extra info goes here");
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
		Long referenceA = null;
		try
		{
			if(checker.isLongNotDefault(this, referenceA))
			{
				failer.failLongNotDefault(this, "referenceA");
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
		long valueA = 0;
		if(checker.isLongNotDefault(this, valueA))
		{
			failer.failLongNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testObjectDefaultChangedNoFail() {
		long valueA = 1;
		checker.setLongDefault(valueA);
		if(checker.isLongNotDefault(this, valueA))
		{
			failer.failLongNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*LongNotDefaultTest.testObjectNotDefaultFailNoMessage: Long 'valueA'(1) is NOT default(0).*

*LongNotDefaultTest.testObjectNotDefaultFailMessage: Long 'valueA'(1) is NOT default(0). Extra info goes here.*

*LongNotDefaultTest.testObjectNullFail: Long 'referenceA'(null) is NOT default(0).*