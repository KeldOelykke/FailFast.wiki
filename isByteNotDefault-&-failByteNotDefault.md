[ByteNotDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/bytes/ByteNotDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotDefaultFailNoMessage() {
		byte valueA = 1;
		try
		{
			if(checker.isByteNotDefault(this, valueA))
			{
				failer.failByteNotDefault(this, "valueA");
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
		byte valueA = 1;
		try
		{
			if(checker.isByteNotDefault(this, valueA))
			{
				failer.failByteNotDefault(this, "valueA", "Extra info goes here");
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
		Byte referenceA = null;
		try
		{
			if(checker.isByteNotDefault(this, referenceA))
			{
				failer.failByteNotDefault(this, "referenceA");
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
		byte valueA = 0;
		if(checker.isByteNotDefault(this, valueA))
		{
			failer.failByteNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testObjectDefaultChangedNoFail() {
		byte valueA = 1;
		checker.setByteDefault(valueA);
		if(checker.isByteNotDefault(this, valueA))
		{
			failer.failByteNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}


***

*ByteNotDefaultTest.testObjectNotDefaultFailNoMessage: Byte 'valueA'(1) is NOT default(0).*

*ByteNotDefaultTest.testObjectNotDefaultFailMessage: Byte 'valueA'(1) is NOT default(0). Extra info goes here.*
*ByteNotDefaultTest.testObjectNullFail: Byte 'referenceA'(null) is NOT default(0).*