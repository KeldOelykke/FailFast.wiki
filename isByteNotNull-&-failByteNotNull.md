[ByteNotNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/bytes/ByteNotNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotNullFailNoMessage() {
		Byte referenceNotNull = new Byte((byte)0);
		try
		{
			if(checker.isByteNotNull(this, referenceNotNull))
			{
				failer.failByteNotNull(this, "referenceNotNull");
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
	public void testObjectNotNullFailMessage() {
		Byte referenceNotNull = new Byte((byte)0);
		try
		{
			if(checker.isByteNotNull(this, referenceNotNull))
			{
				failer.failByteNotNull(this, "referenceNotNull", "Extra info goes here");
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
	public void testObjectNullNoFail() {
		Byte referenceNull = null;
		if(checker.isByteNotNull(this, referenceNull))
		{
			failer.failByteNotNull(this, "referenceNull");
		}
		assertTrue("Expected referenceNull to pass the not-null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ByteNotNullTest.testObjectNotNullFailNoMessage: Byte 'referenceNotNull'(0) is NOT null.*

*ByteNotNullTest.testObjectNotNullFailMessage: Byte 'referenceNotNull'(0) is NOT null. Extra info goes here.*